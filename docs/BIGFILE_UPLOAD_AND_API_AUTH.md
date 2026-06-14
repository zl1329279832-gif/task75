# 大文件分片上传 & Strapi API 验签 — 新人交接文档

> 涉及源文件（只读，本文档不修改任何业务代码）：
> - `src/packages/helpers/LargeUploadFile.js`
> - `src/packages/http/request.js`
> - `strapi5/src/middlewares/interception.js`
> - `src/packages/helpers/index.js`（`encrypt` / `decrypt`）
> - `strapi5/src/helpers/utils.js`（`aesEncrypt` / `aesDecrypt`）
> - `src/app/main.js`（事件监听注册）
> - `src/app/plugins/apis-plugin/index.js`（`sing` 头注入）
> - `src/app/api/index.js`（手动调用时的 `sing` 头注入）
> - `src/app/config/index.js`（AES key / iv）

---

## 目录

- [一、大文件分片上传全流程](#一大文件分片上传全流程)
  - [1.1 整体架构](#11-整体架构)
  - [1.2 时序图：完整上传流程](#12-时序图完整上传流程)
  - [1.3 MD5 计算](#13-md5-计算)
  - [1.4 分片大小](#14-分片大小)
  - [1.5 上传与合并时机（zoneNowIndex）](#15-上传与合并时机zonenowindex)
  - [1.6 lscache 断点续传](#16-lscache-断点续传)
  - [1.7 暂停 / 继续状态恢复](#17-暂停--继续状态恢复)
  - [1.8 时序图：暂停 → 继续](#18-时序图暂停--继续)
  - [1.9 后端接口说明](#19-后端接口说明)
- [二、Strapi sing 头验签 & Redis 防重](#二strapi-sing-头验签--redis-防重)
  - [2.1 整体架构](#21-整体架构)
  - [2.2 时序图：签名生成 → 验签 → 响应事件](#22-时序图签名生成--验签--响应事件)
  - [2.3 前端 sing 头生成](#23-前端-sing-头生成)
  - [2.4 sing 头注入方式](#24-sing-头注入方式)
  - [2.5 Strapi 中间件验签流程](#25-strapi-中间件验签流程)
  - [2.6 Redis 防重放](#26-redis-防重放)
  - [2.7 Alova responded 事件与前端事件总线的关系](#27-alova-responded-事件与前端事件总线的关系)
  - [2.8 时序图：请求失败时的事件链](#28-时序图请求失败时的事件链)
- [三、快速参考表](#三快速参考表)

---

## 一、大文件分片上传全流程

### 1.1 整体架构

`LargeUploadFile` 是一个纯前端类，使用 **axios**（非 alova）直接与 `/bigfile` 后端通信。核心思路：

```
用户选文件 → 整文件 MD5 → 切片（每片 3 MB）→ 逐片 MD5 → 并行上传全部切片
→ 后端返回 zoneNowIndex === blockCnt-1 时触发合并 → 清 lscache → 回调
```

### 1.2 时序图：完整上传流程

```mermaid
sequenceDiagram
    participant U as 用户（<input type="file">）
    participant L as LargeUploadFile
    participant LC as lscache（localStorage）
    participant S as 后端 /bigfile

    U->>L: handleChangeFile(evt)
    L->>L: reset()，清 lscache('locaFiles')
    L->>LC: lscache.set('locaFiles', [])

    loop 每个选中文件
        L->>L: fileToBase(file) → ArrayBuffer
        L->>L: md5(base64) → fileMD5（整文件）
        L->>L: getFileChunkList(file, 3000KB)
        Note over L: 每个切片计算 bmd5 = md5(切片 ArrayBuffer)
    end

    loop 每个文件
        L->>S: GET /bigfile/clearCaches?fileMd5=xxx
        S-->>L: OK

        loop 每个切片（并行 Promise.all）
            L->>S: POST /bigfile/upload（multipart/form-data）
            Note right of L: params: fileMd5, md5, blockCnt,<br/>bmd5, idx, file
            S-->>L: { code: '1', data: { zoneNowIndex } }
            L->>LC: lscache.set('locaFiles', { [fileMD5]: [bmd5,...] })
            L->>L: 更新 this.progress → handleProgress()
        end
    end

    L->>L: Promise.all(allHtpp) 全部完成
    Note over L: 检查 res.data.data.zoneNowIndex === blockCnt - 1

    L->>S: POST /bigfile/merge?fmd5=xxx  body=["bigFile"]
    S-->>L: 合并结果
    L->>LC: 清空该文件的 locaFiles 记录
    L->>U: handleMerge(res) 回调
```

### 1.3 MD5 计算

| 层级 | 计算对象 | 算法 | 用途 |
|------|---------|------|------|
| 整文件 MD5（`fileMD5`） | 整个文件的 ArrayBuffer | `js-md5` 的 `md5()` | 文件唯一标识，用于清缓存、上传参数、合并请求、lscache key |
| 切片 MD5（`bmd5`） | 单个切片的 ArrayBuffer | `js-md5` 的 `md5()` | 上传时传给后端做校验，断点续传时用于判断是否已上传 |

计算流程：

```js
// 1. 整文件 MD5
const base64 = await this.fileToBase(file)     // FileReader.readAsArrayBuffer
const fileMD5 = md5(base64)                     // → "a1b2c3..."

// 2. 切片 MD5（在 getFileChunkList 中）
const blob = files.slice(cur, cur + chunkSize)
const base64 = await this.fileToBase(blob)
const bmd5 = md5(base64)                        // 每个切片独立 MD5
```

### 1.4 分片大小

```
chunkSize = 1024 × 3000 = 3,072,000 bytes ≈ 3 MB
```

硬编码在 `handleChangeFile` 中：

```js
this.chunkFiles[fileMD5] = await this.getFileChunkList(file, 1024 * 3000)
```

### 1.5 上传与合并时机（zoneNowIndex）

**关键设计**：合并不能仅靠前端判断"所有 Promise 都 resolve 了"，还需要后端确认最后一个切片已落盘。

```js
// uploadFile() 中
Promise.all(allHtpp).then((values) => {
    values.forEach((res) => {
        if (res && res.data) {
            // zoneNowIndex === blockCnt - 1 表示后端确认收到最后一个切片
            if (res.data.data.zoneNowIndex === res.params.blockCnt - 1) {
                this.httpMergeFile({ fileMd5: res.params.fileMd5 })
            }
        }
    })
})
```

判断逻辑：

| 条件 | 含义 |
|------|------|
| `res.data.data.zoneNowIndex === res.params.blockCnt - 1` | 后端返回的"当前已到达的切片索引"等于"总切片数 - 1"，即最后一个切片已写入 |

> **注意**：代码注释明确说明——"并不能单依靠返回的 zoneNowIndex 来判断，因为数据传输是异步的"。所以用 `Promise.all` 先等所有 axios 请求完成，**再**逐个检查返回值中的 `zoneNowIndex`。

### 1.6 lscache 断点续传

`lscache` 是一个 localStorage 封装库，用于持久化已上传成功的切片信息。

数据结构：

```js
// lscache key: 'locaFiles'
// value: { [fileMD5]: [bmd5_1, bmd5_2, ...] }
{
    "a1b2c3d4e5": ["chunk_md5_0", "chunk_md5_1", "chunk_md5_3"],
    "f6g7h8i9j0": ["chunk_md5_0"]
}
```

写入时机：每个切片上传成功（`data.code === '1'`）后：

```js
this.locaFileSuccess[params.fileMd5].push(params.bmd5)
lscache.set('locaFiles', this.locaFileSuccess)
```

读取时机：继续上传 `handleKeepUpload()` 中。

### 1.7 暂停 / 继续状态恢复

#### 暂停（handlePauseUpload）

```js
handlePauseUpload() {
    this.cancel.forEach((val) => { val(); });
}
```

原理：每个 `httpUploadFile` 调用都创建了一个 axios `CancelToken`，cancel 函数被 push 到 `this.cancel` 数组。暂停时遍历调用所有 cancel 函数，使正在飞行的请求被取消。

**暂停后的状态**：
- `this.chunkFiles` 仍保留所有切片信息（内存中）
- `lscache('locaFiles')` 保留了已成功切片的 bmd5 列表（持久化）
- 被 cancel 的请求进入 `.catch(() => {})` 静默吞掉错误

#### 继续（handleKeepUpload）

```js
handleKeepUpload() {
    const locaFiles = lscache.get('locaFiles')     // 读 localStorage
    const allHtpp = [];
    for (const fileKey in this.chunkFiles) {
        this.chunkFiles[fileKey].forEach((chunkFile) => {
            if (locaFiles[fileKey] && locaFiles[fileKey].length) {
                const findData = locaFiles[fileKey].find(
                    (locaFile) => locaFile === chunkFile.fileMD5
                )
                if (!findData) {                   // 该切片未上传过
                    allHtpp.push(this.httpUploadFile({...}))
                }
            }
        })
    }
    this.uploadFile(allHtpp)                       // 复用上传+合并逻辑
}
```

恢复逻辑：

1. 从 `lscache` 读取已成功的切片 bmd5 列表
2. 遍历内存中的 `this.chunkFiles`，对每个切片检查其 `fileMD5`（即 bmd5）是否在已成功列表中
3. **不在**列表中的切片 → 重新发起上传
4. **在**列表中的切片 → 跳过
5. 最后复用 `uploadFile()` 的 `Promise.all` + `zoneNowIndex` 合并逻辑

> **前提**：暂停 → 继续必须在同一次页面会话中（`this.chunkFiles` 在内存里）。刷新页面后 `this.chunkFiles` 丢失，需要用户重新选择文件，但 `lscache` 中已成功的切片记录仍在，新实例的 `handleKeepUpload` 可利用它。

### 1.8 时序图：暂停 → 继续

```mermaid
sequenceDiagram
    participant U as 用户
    participant L as LargeUploadFile
    participant LC as lscache
    participant S as 后端 /bigfile

    Note over L: 上传进行中...
    L->>S: POST /upload（切片 0）
    S-->>L: code=1, zoneNowIndex=0
    L->>LC: locaFiles[fileMD5] = [bmd5_0]

    L->>S: POST /upload（切片 1）
    S-->>L: code=1, zoneNowIndex=1
    L->>LC: locaFiles[fileMD5] = [bmd5_0, bmd5_1]

    U->>L: handlePauseUpload()
    L->>S: cancel 切片 2, 3, 4...（CancelToken）
    Note over L: this.cancel.forEach(c => c())<br/>未完成请求被取消，catch 静默吞掉

    Note over U: 用户点击继续

    U->>L: handleKeepUpload()
    L->>LC: lscache.get('locaFiles')
    LC-->>L: { fileMD5: [bmd5_0, bmd5_1] }
    Note over L: 遍历 chunkFiles：<br/>切片 0 bmd5 匹配 → 跳过<br/>切片 1 bmd5 匹配 → 跳过<br/>切片 2 不在列表 → 重新上传<br/>切片 3 不在列表 → 重新上传...

    L->>S: POST /upload（切片 2）
    L->>S: POST /upload（切片 3）
    Note over L: Promise.all → zoneNowIndex 检查 → 合并
```

### 1.9 后端接口说明

> **注意**：后端 `/bigfile` 服务的实现代码**不在本仓库中**。以下根据前端调用方式反推接口契约。

| 接口 | 方法 | 参数 | 说明 |
|------|------|------|------|
| `/bigfile/clearCaches` | GET | `?fileMd5=xxx` | 清除该文件在服务器上的临时切片缓存（开始新上传前调用） |
| `/bigfile/upload` | POST | multipart/form-data：`fileMd5`, `md5`, `blockCnt`, `bmd5`, `idx`, `file` | 上传单个切片。返回 `{ code: '1', data: { zoneNowIndex } }` |
| `/bigfile/merge` | POST | query: `?fmd5=xxx`，body: `["bigFile"]` | 通知后端将所有切片合并为完整文件 |

参数说明：

| 参数 | 含义 |
|------|------|
| `fileMd5` | 整文件 MD5，文件唯一标识 |
| `md5` | 同 `fileMd5`（代码中传了两次） |
| `blockCnt` | 总切片数 |
| `bmd5` | 当前切片的 MD5 |
| `idx` | 当前切片序号（0-based） |
| `file` | 切片 File 对象 |

---

## 二、Strapi sing 头验签 & Redis 防重

### 2.1 整体架构

```
前端 encrypt({ name: 'bag', random: nanoid() }) → AES 密文 → 作为 sing 请求头
    ↓
Strapi middleware（interception.js）
    ↓
检查 sing 头 → Redis 查重 → AES 解密验证 name==='bag' → 放行或 403
    ↓
Alova responded 回调 → emit API:SUCCESS / API:REQUEST → 事件总线 → UI 提示
```

### 2.2 时序图：签名生成 → 验签 → 响应事件

```mermaid
sequenceDiagram
    participant FE as 前端（ApisPlugin / api/index.js）
    participant CR as CryptoJS（AES-CBC）
    participant AL as Alova Instance（request.js）
    participant SM as Strapi Middleware（interception.js）
    participant RD as Redis
    participant EV as EventEmitter
    participant UI as Naive UI Message

    FE->>CR: encrypt(JSON.stringify({name:'bag', random:nanoid()}), iv, key)
    CR-->>FE: AES 密文字符串
    FE->>AL: httpPost/httpGet(url, params, { headers: { sing: 密文 } })

    AL->>SM: HTTP 请求（携带 sing 头）
    SM->>SM: ctx.request.url.startsWith('/api')?

    alt 非 /api 路径
        SM->>SM: await next()（直接放行）
    else /api 路径
        SM->>SM: 检查 ctx.request.header.sing 是否存在

        alt 缺少 sing 头
            SM-->>AL: 403 'missing sing signature'
        else 有 sing 头
            SM->>RD: GET sing值
            RD-->>SM: null 或 已存在的值

            alt Redis 中已存在（重放攻击）
                SM-->>AL: 403 'signature exists'
            else Redis 中不存在
                SM->>CR: aesDecrypt(sing密文)
                CR-->>SM: { name: 'bag', random: '...' }

                alt name !== 'bag'
                    SM-->>AL: 403 'invalid signature'
                else name === 'bag'
                    SM->>RD: SET sing值 1, EXPIRE 600s
                    SM->>SM: await next()
                    SM-->>AL: 正常响应（2xx JSON）
                end
            end
        end
    end

    AL->>AL: responded(response)
    alt 2xx + application/json
        AL->>EV: emit('API:SUCCESS', { json, response })
    else 非 2xx 或非 JSON
        AL->>EV: emit('API:REQUEST', { text, response })
        EV->>UI: window.$naive.message.warning(错误信息)
    end
```

### 2.3 前端 sing 头生成

明文结构：

```json
{
    "name": "bag",
    "random": "V1StGXR8_Z5jdHi6B-myT"
}
```

- `name` 固定为 `"bag"`，后端验签时校验
- `random` 由 `nanoid()` 生成的随机字符串，确保每次加密结果不同

加密方式：

```js
// src/packages/helpers/index.js
function encrypt(word, iv, key) {
    const srcs = CryptoJS.enc.Utf8.parse(word);
    const encrypted = CryptoJS.AES.encrypt(srcs, key, {
        iv: iv,
        mode: CryptoJS.mode.CBC,
        padding: CryptoJS.pad.Pkcs7
    });
    return encrypted.toString();   // → Base64 格式的 AES 密文
}
```

密钥配置（`src/app/config/index.js`）：

```
key = CryptoJS.enc.Utf8.parse('0132456789ABCDEF')   // 128-bit AES
iv  = CryptoJS.enc.Utf8.parse('0132456789ABCDEF')   // 与 key 相同
```

> 后端 `strapi5/src/helpers/config.js` 中配置了完全一致的 key 和 iv，确保两端可以互相加解密。

### 2.4 sing 头注入方式

前端有**两条路径**将 `sing` 头附加到请求中：

#### 路径 A：ApisPlugin 自动注入（框架注册的 API）

```
main.js → ApisPlugin.httpConfig = { headers: { sing: encrypt(...) } }
                ↓
ApisPlugin.install() → 每个 api.httpPost/httpGet 自动 spread httpConfig
                ↓
request.js → httpPost(url, params, { headers: { sing: ... } })
                ↓
alova Method config → 发出请求时携带 sing 头
```

`ApisPlugin` 在 `install()` 中将 `this.httpConfig` 合并到每个自动生成的 API 方法的 config 中：

```js
// src/app/plugins/apis-plugin/index.js
api.httpPost = (params, config) =>
    ctx.http.httpPost(api.url, params, { ...config, ...this.httpConfig })
```

#### 路径 B：手动注入（api/index.js 中的封装）

```js
// src/app/api/index.js
const http = (url, params, config = {}) => {
    return httpPost(url, params, {
        headers: {
            'sing': encrypt(JSON.stringify({ name: 'bag', random: nanoid() }), iv, key)
        },
        ...config
    })
}
```

此路径在每次调用时**重新生成** random 和密文（更安全），而路径 A 在 `httpConfig` 赋值时只生成一次。

### 2.5 Strapi 中间件验签流程

`strapi5/src/middlewares/interception.js` 的完整判断逻辑：

```mermaid
flowchart TD
    A[请求进入] --> B{URL 以 /api 开头?}
    B -- 否 --> C[await next 放行]
    B -- 是 --> D{header.sing 存在?}
    D -- 否 --> E[403 missing sing signature]
    D -- 是 --> F[Redis GET sing值]
    F --> G{Redis 中已存在?}
    G -- 是 --> H[403 signature exists]
    G -- 否 --> I[aesDecrypt sing]
    I --> J{解密结果.name === 'bag'?}
    J -- 否 --> K[403 invalid signature]
    J -- 是 --> L[Redis SET sing=1, EXPIRE 600s]
    L --> M[await next 放行]
```

### 2.6 Redis 防重放

| 步骤 | 操作 | 说明 |
|------|------|------|
| 1 | `redisClient.get(sing)` | 检查该密文是否已被使用过 |
| 2 | `redisClient.set(sing, 1)` | 标记为已使用 |
| 3 | `redisClient.expire(sing, 600)` | 10 分钟后自动清除（允许复用） |

设计意图：

- 同一个 `sing` 密文在 10 分钟内只能使用一次，防止抓包重放
- 10 分钟后 Redis key 过期，理论上该密文可再次使用；但由于前端（路径 B）每次生成不同的 `random`，实际不会复用同一密文
- **注意**：路径 A（`ApisPlugin.httpConfig`）在整个会话中只生成一次密文，这意味着 10 分钟后该密文过期，后续请求会被 403。这是一个潜在的已知限制

> 代码注释 `// 1分钟过期` 与实际代码 `60 * 10`（= 600 秒 = 10 分钟）不一致，以代码为准。

### 2.7 Alova responded 事件与前端事件总线的关系

`request.js` 中 alova 实例配置了 `responded` 回调（相当于全局响应拦截器）：

```js
async responded(response) {
    const contentType = response.headers.get("content-type");
    if (response.status >= 200 && response.status < 300
        && contentType && contentType.indexOf("application/json") !== -1) {
        const json = await response.json();
        emitter.emit('API:SUCCESS', { json, response })  // 成功
        return Promise.resolve(json);
    } else {
        const text = await response.text();
        emitter.emit('API:REQUEST', { text, response })  // 失败（命名有些反直觉）
        return Promise.reject(response);
    }
}
```

事件总线（`src/packages/middleware/index.js`）：

| 事件名 | 触发条件 | 执行模式 | 监听方 |
|--------|---------|---------|--------|
| `API:SUCCESS` | 2xx 且 Content-Type 为 application/json | parallel | 目前**无监听者**（预留给业务扩展） |
| `API:REQUEST` | 非 2xx 或非 JSON 响应 | parallel | `main.js` 中注册，弹出 Naive UI warning |

`main.js` 中的错误处理：

```js
middleware.eventEmitter.on('API:REQUEST', ({ json, text, response }) => {
    // 优先展示 text（纯文本错误）
    // 否则解析 json.error.details 逐条展示
    // 兜底显示 response.statusText
})
```

> **命名说明**：`API:REQUEST` 事件名看起来像"请求中"，但实际是"请求**失败**"时触发的。这是历史命名，理解时需注意。

### 2.8 时序图：请求失败时的事件链

```mermaid
sequenceDiagram
    participant C as 业务组件
    participant AL as Alova Instance
    participant SM as Strapi Middleware
    participant EM as EventEmitter
    participant MN as main.js 监听器
    participant UI as Naive UI

    C->>AL: httpPost('/some-api', data)
    AL->>SM: 请求 + sing 头

    alt 验签失败（403）
        SM-->>AL: 403 'signature exists'
        AL->>AL: responded(): status=403, 非 2xx
        AL->>AL: response.text() → 'signature exists'
        AL->>EM: emit('API:REQUEST', { text: 'signature exists', response })
        EM->>MN: 回调触发
        MN->>UI: window.$naive.message.warning('signature exists')
    else 验签通过但业务报错（400/500 JSON）
        SM-->>AL: 400 { error: { message: '...', details: [...] } }
        AL->>AL: responded(): status=400, 非 2xx
        AL->>AL: response.text() → JSON 字符串
        AL->>EM: emit('API:REQUEST', { text: '...', response })
        EM->>MN: 回调触发
        MN->>MN: 解析 json.error.details
        MN->>UI: 逐条 warning 展示
    end

    AL-->>C: Promise.reject(response)
```

---

## 三、快速参考表

### 大文件上传

| 项目 | 值 |
|------|---|
| 分片大小 | `1024 × 3000` = ~3 MB |
| MD5 库 | `js-md5` |
| 整文件 MD5 | `md5(FileReader.readAsArrayBuffer(file))` |
| 切片 MD5 | `md5(FileReader.readAsArrayBuffer(blob))` |
| HTTP 客户端 | axios（非 alova） |
| 上传并发 | 所有切片 `Promise.all` 并行 |
| 合并触发 | `zoneNowIndex === blockCnt - 1` 且 Promise.all 完成 |
| 断点续传存储 | `lscache.set('locaFiles', { [fileMD5]: [bmd5...] })` |
| 暂停机制 | axios CancelToken，cancel 函数数组 |
| 继续机制 | 读 lscache → 跳过已上传切片 → 重传剩余切片 |

### Strapi 验签

| 项目 | 值 |
|------|---|
| 加密算法 | AES-128-CBC |
| 填充 | PKCS7 |
| Key | `0132456789ABCDEF`（UTF-8 parse） |
| IV | `0132456789ABCDEF`（UTF-8 parse） |
| 明文结构 | `{ name: 'bag', random: nanoid() }` |
| 请求头名 | `sing`（注意不是 `sign`） |
| 中间件位置 | `strapi5/src/middlewares/interception.js` |
| 拦截范围 | URL 以 `/api` 开头的请求 |
| Redis 过期时间 | 600 秒（10 分钟），代码注释误写为 1 分钟 |
| 防重放 | Redis SET → EXPIRE，同一密文 10 分钟内只能用一次 |
| 响应成功事件 | `API:SUCCESS`（目前无监听者） |
| 响应失败事件 | `API:REQUEST`（main.js 监听，弹 Naive UI warning） |
