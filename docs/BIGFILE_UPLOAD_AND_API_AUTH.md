# 大文件分片上传 & API 签名鉴权 交接文档

> 涉及源码：`src/packages/helpers/LargeUploadFile.js`、`src/packages/http/request.js`、`strapi5/src/middlewares/interception.js`
> 本文档仅描述现有实现，不修改任何业务代码。

---

## 目录

- [第一部分：大文件分片上传](#第一部分大文件分片上传)
  - [整体架构](#整体架构)
  - [核心概念](#核心概念)
  - [分片上传全流程时序图](#分片上传全流程时序图)
  - [流程详解](#流程详解)
  - [暂停与继续上传](#暂停与继续上传)
  - [暂停/继续时序图](#暂停继续时序图)
  - [进度计算](#进度计算)
- [第二部分：API 签名鉴权](#第二部分api-签名鉴权)
  - [整体架构](#整体架构-1)
  - [签名生成与验证时序图](#签名生成与验证时序图)
  - [前端签名生成](#前端签名生成)
  - [后端签名验证 (interception 中间件)](#后端签名验证-interception-中间件)
  - [Redis 防重放机制](#redis-防重放机制)
  - [alova responded 事件体系](#alova-responded-事件体系)
  - [EventEmitter 事件总线](#eventemitter-事件总线)
  - [两套体系的关系](#两套体系的关系)

---

## 第一部分：大文件分片上传

### 整体架构

大文件上传**使用 axios 直接请求** `baseURL: '/bigfile'`，**不走 alova**，因此也**不经过 Strapi 的 `interception` 签名中间件**（该中间件只拦截 `/api` 前缀的请求）。

```
┌─────────────────────────────────────────────────┐
│                  前端 (Vue 3)                     │
│                                                   │
│  LargeUploadFile 类 (axios + js-md5 + lscache)    │
│       │                                           │
│       ├── POST /bigfile/upload     (分片上传)      │
│       ├── POST /bigfile/merge      (合并文件)      │
│       └── GET  /bigfile/clearCaches(清除服务端缓存) │
└───────────────────────┬─────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│               后端 (大文件服务)                    │
│   接收分片 → 按 fileMd5 暂存 → 合并完整文件        │
└─────────────────────────────────────────────────┘
```

### 核心概念

| 概念 | 说明 | 来源 |
|------|------|------|
| **fileMD5** | 整个文件的 MD5 哈希值，通过 `md5(ArrayBuffer)` 计算。作为该文件在上传全生命周期中的唯一标识 | `LargeUploadFile.js:96` |
| **bmd5** | 单个分片的 MD5 哈希值（Block MD5），用于标识每一个分片，断点续传时用来判断该片是否已上传成功 | `LargeUploadFile.js:64` |
| **blockCnt** | 该文件切分后的分片总数 | `LargeUploadFile.js:111` |
| **idx** | 当前分片的序号，从 0 开始 | `LargeUploadFile.js:113` |
| **chunkSize** | 分片大小，硬编码为 `1024 * 3000` 字节（≈2.93 MB） | `LargeUploadFile.js:98` |
| **zoneNowIndex** | 服务端返回的当前已接收分片索引，当 `zoneNowIndex === blockCnt - 1` 时表示最后一片已到达 | `LargeUploadFile.js:79` |
| **locaFiles** | lscache 中存储的已上传成功分片记录，结构为 `{ [fileMd5]: [bmd5, bmd5, ...] }` | `LargeUploadFile.js:154` |

### 分片上传全流程时序图

```
用户                  LargeUploadFile               浏览器 lscache              后端 /bigfile
 │                        │                              │                          │
 │  选择文件(input change) │                              │                          │
 │───────────────────────>│                              │                          │
 │                        │                              │                          │
 │                        │── reset() 重置内部状态         │                          │
 │                        │── lscache.set('locaFiles',[]) │                          │
 │                        │                              │                          │
 │                        │  ┌────────────────────────┐   │                          │
 │                        │  │ 遍历每个选中文件:        │   │                          │
 │                        │  │  1. fileToBase(file)    │   │                          │
 │                        │  │     → 读取为 ArrayBuffer│   │                          │
 │                        │  │  2. md5(ArrayBuffer)    │   │                          │
 │                        │  │     → 得到 fileMD5      │   │                          │
 │                        │  │  3. getFileChunkList()  │   │                          │
 │                        │  │     → 按 2.93MB 切片    │   │                          │
 │                        │  │     → 每片计算 bmd5     │   │                          │
 │                        │  └────────────────────────┘   │                          │
 │                        │                              │                          │
 │                        │  ┌────────────────────────┐   │                          │
 │                        │  │ 遍历每个文件的分片:      │   │                          │
 │                        │  │                        │   │                          │
 │                        │  │ GET /clearCaches ───────│───│─────────────────────────>│
 │                        │  │   ?fileMd5=xxx         │   │          清除旧缓存       │
 │                        │  │                        │   │                          │
 │                        │  │ POST /upload (chunk 0) │   │                          │
 │                        │  │ POST /upload (chunk 1) │   │                          │
 │                        │  │ POST /upload (chunk 2) ─────│─── 并行上传所有分片 ─────>│
 │                        │  │ ...                    │   │                          │
 │                        │  │ POST /upload (chunk N) │   │                          │
 │                        │  └────────────────────────┘   │                          │
 │                        │                              │                          │
 │                        │          每片上传成功后:       │                          │
 │                        │── locaFileSuccess[fileMd5]    │                          │
 │                        │     .push(bmd5) ──────────────│                          │
 │                        │── lscache.set('locaFiles',    │                          │
 │                        │     locaFileSuccess) ─────────│                          │
 │                        │                              │                          │
 │                        │  ┌────────────────────────┐   │                          │
 │                        │  │ Promise.all 全部完成后:  │   │                          │
 │                        │  │ 检查 zoneNowIndex       │   │                          │
 │                        │  │ === blockCnt - 1        │   │                          │
 │                        │  │       ↓ 是              │   │                          │
 │                        │  │ POST /merge ────────────│───│─────────────────────────>│
 │                        │  │   ?fmd5=fileMd5         │   │       合并所有分片         │
 │                        │  └────────────────────────┘   │                          │
 │                        │                              │                          │
 │                        │── 合并成功后清除 locaFiles     │                          │
 │                        │   中该文件的记录 ──────────────│                          │
 │                        │                              │                          │
 │  handleMerge 回调 <────│                              │                          │
 │                        │                              │                          │
```

### 流程详解

#### 1. 文件选择与 MD5 计算 (`handleChangeFile`)

```
用户选择文件 → 触发 input 的 change 事件 → 调用 handleChangeFile(evt)
```

对每一个文件执行：

1. **读取为 ArrayBuffer**：`fileToBase(file)` 通过 `FileReader.readAsArrayBuffer` 读取完整文件
2. **计算文件级 MD5**：`md5(arrayBuffer)` 得到 `fileMD5`，作为该文件唯一标识
3. **切片**：`getFileChunkList(file, 1024 * 3000)` 按 ≈2.93MB 切割
   - 每个切片同样读取为 ArrayBuffer 并计算 `bmd5`（分片级 MD5）
   - 每片包含：`{ blob, file, name, number(序号), fileMD5(分片MD5) }`

#### 2. 清除服务端缓存 (`httpClearCaches`)

上传前先调用 `GET /bigfile/clearCaches?fileMd5=xxx` 清除服务端该文件的旧分片缓存，确保重新上传时不会被旧数据干扰。

#### 3. 并行上传所有分片 (`httpUploadFile`)

所有分片的上传请求被收集到 `allHttp` 数组中，通过 `Promise.all` **并行发送**：

```
POST /bigfile/upload
Content-Type: multipart/form-data

参数:
  fileMd5   - 文件整体 MD5（文件唯一标识）
  md5       - 同 fileMd5
  blockCnt  - 分片总数
  bmd5      - 当前分片的 MD5
  idx       - 当前分片序号（0-based）
  file      - 分片文件 File 对象
```

每个请求通过 axios 的 `CancelToken` 注册取消函数，存入 `this.cancel` 数组，供暂停时使用。

#### 4. 上传成功后的 lscache 记录

每片上传成功（`res.data.code === '1'`）后：
- 将该片的 `bmd5` 追加到 `locaFileSuccess[fileMd5]` 数组
- 调用 `lscache.set('locaFiles', locaFileSuccess)` 持久化到 localStorage

这是断点续传的核心数据：它记录了"哪些分片已经成功上传到服务端"。

#### 5. 合并判断 (`zoneNowIndex`)

当 `Promise.all` 全部完成后，遍历所有返回值：

```js
if (res.data.data.zoneNowIndex === res.params.blockCnt - 1) {
    this.httpMergeFile({ fileMd5: res.params.fileMd5 })
}
```

- `zoneNowIndex`：服务端返回的当前已接收分片索引
- 当 `zoneNowIndex === blockCnt - 1` 时，说明**最后一片已到达服务端**，触发合并

> **注意**：代码注释明确说明"不能单依靠 `zoneNowIndex` 来判断"，必须等 `Promise.all` 全部完成后再检查，因为分片是异步并发传输的。

#### 6. 合并文件 (`httpMergeFile`)

```
POST /bigfile/merge?fmd5={fileMd5}
Body: ["bigFile"]
```

合并成功后：
- 清空 lscache 中该文件的分片记录：`locaFiles[fileMd5] = []`
- 调用 `this.options.handleMerge(res)` 通知业务层

---

### 暂停与继续上传

#### 暂停 (`handlePauseUpload`)

遍历 `this.cancel` 数组，逐一调用 axios 的 CancelToken 取消函数：

```js
handlePauseUpload() {
    this.cancel.forEach((val) => { val(); });
}
```

- 所有正在传输的 HTTP 请求被立即中止
- 已经成功上传的分片记录保留在 lscache 中
- 类实例的 `chunkFiles`（切片元数据）仍然保留在内存中

#### 继续 (`handleKeepUpload`)

```js
handleKeepUpload() {
    const locaFiles = lscache.get('locaFiles')  // 读取已上传记录
    for (const fileKey in this.chunkFiles) {
        this.chunkFiles[fileKey].forEach((chunkFile) => {
            // 如果该分片的 bmd5 不在已上传列表中 → 需要补传
            const findData = locaFiles[fileKey].find((locaFile) => locaFile === chunkFile.fileMD5)
            if (!findData) {
                allHtpp.push(this.httpUploadFile({...}))
            }
        })
    }
    this.uploadFile(allHtpp)
}
```

**状态恢复过程**：

1. 从 `lscache.get('locaFiles')` 读取已上传成功的分片 bmd5 列表
2. 遍历内存中保留的 `this.chunkFiles`（所有分片的元数据）
3. 对每个分片，用其 `bmd5` 在已上传列表中查找
4. **未找到** → 该片需要补传，加入新的上传队列
5. 收集所有待补传请求，再次通过 `Promise.all` 并行上传
6. 上传完成后同样检查 `zoneNowIndex` 触发合并

### 暂停/继续时序图

```
用户                  LargeUploadFile               lscache                     后端
 │                        │                           │                          │
 │                        │── chunk 0 上传成功 ────────│── set locaFiles          │
 │                        │── chunk 1 上传成功 ────────│── set locaFiles          │
 │                        │── chunk 2 上传中...        │                          │
 │                        │                           │                          │
 │  点击暂停              │                           │                          │
 │───────────────────────>│                           │                          │
 │                        │── cancel[0]()             │                          │
 │                        │── cancel[1]()             │                          │
 │                        │── cancel[2]() ── ×中止请求 │                          │
 │                        │                           │                          │
 │                        │  此时 lscache 状态:        │                          │
 │                        │  locaFiles = {            │                          │
 │                        │    "fileMd5": [           │                          │
 │                        │      "chunk0_bmd5",       │                          │
 │                        │      "chunk1_bmd5"        │                          │
 │                        │    ]                      │                          │
 │                        │  }                        │                          │
 │                        │  内存中保留 chunkFiles      │                          │
 │                        │  (所有分片元数据)           │                          │
 │                        │                           │                          │
 │       ...等待...        │                           │                          │
 │                        │                           │                          │
 │  点击继续              │                           │                          │
 │───────────────────────>│                           │                          │
 │                        │── lscache.get('locaFiles') │                          │
 │                        │<──────────────────────────│                          │
 │                        │                           │                          │
 │                        │  对比 chunkFiles 与 locaFiles:                        │
 │                        │  chunk 0 bmd5 已存在 → 跳过                           │
 │                        │  chunk 1 bmd5 已存在 → 跳过                           │
 │                        │  chunk 2 bmd5 未找到 → 补传                           │
 │                        │  chunk 3 bmd5 未找到 → 补传                           │
 │                        │  ...                      │                          │
 │                        │                           │                          │
 │                        │── POST /upload (chunk 2) ─│──────────────────────────>│
 │                        │── POST /upload (chunk 3) ─│──────────────────────────>│
 │                        │── ...                     │                          │
 │                        │                           │                          │
 │                        │  全部完成 → 检查 zoneNowIndex → 触发 merge            │
 │                        │                           │                          │
```

> **局限性**：断点续传依赖**内存中的 `chunkFiles`**，如果用户刷新页面，`chunkFiles` 丢失，虽然 lscache 的已上传记录还在，但无法恢复上传（因为缺少分片元数据和 File 对象引用）。因此续传仅支持在同一页面会话中暂停和恢复。

### 进度计算

```js
onUploadProgress: (progressEvent) => {
    const { loaded, total } = progressEvent;
    const progress = Math.round((loaded / total) * 100);
    const number = ((progress + (params.idx * 100)) / (params.blockCnt * 100)) * 100;
}
```

计算公式：`整体进度 = ((当前片传输进度 + 片序号 × 100) / (总片数 × 100)) × 100`

示例（4 片文件，第 2 片传了 50%）：`((50 + 2×100) / (4×100)) × 100 = 62.5%`

> **注意**：由于所有分片并行上传，此进度值反映的是**某一个分片维度的累计进度**，多片并行时进度可能跳跃。

---

## 第二部分：API 签名鉴权

### 整体架构

API 请求（`/api/*`）走 alova HTTP 库，与大文件上传（`/bigfile/*`）的 axios 完全独立。签名鉴权仅作用于 alova 的 API 请求。

```
┌────────────────────────────────────────────────────────────┐
│                      前端 (Vue 3)                           │
│                                                             │
│  main.js                                                    │
│    │                                                        │
│    ├── helpers.encrypt({name:'bag', random: nanoid()})       │
│    │     → 生成 AES 加密的 sing 头                           │
│    │                                                        │
│    └── useApisPlugin.httpConfig.headers.sing = 加密值        │
│          │                                                  │
│          ▼                                                  │
│  ApisPlugin                                                 │
│    └── api.httpGet / api.httpPost                            │
│          → 每次请求携带 httpConfig 中的 sing 头               │
│          │                                                  │
│          ▼                                                  │
│  alova (request.js)                                         │
│    ├── baseURL: '/api'                                      │
│    └── responded 钩子 → EventEmitter 事件分发                │
└─────────────────────────┬──────────────────────────────────┘
                          │  HTTP 请求 (Header: sing=xxx)
                          ▼
┌────────────────────────────────────────────────────────────┐
│                  后端 (Strapi 5)                             │
│                                                             │
│  middlewares.js 注册链:                                      │
│    strapi::logger → strapi::errors → strapi::security       │
│    → ... → global::interception                             │
│                                                             │
│  interception.js                                            │
│    ├── 1. 检查 URL 是否以 API prefix 开头                    │
│    ├── 2. 读取 header.sing                                  │
│    ├── 3. Redis 查重 → 已存在则 403                          │
│    ├── 4. AES 解密 → 校验 name === 'bag'                    │
│    ├── 5. 写入 Redis (TTL 10分钟)                            │
│    └── 6. 放行 next()                                       │
│                                                             │
│  helpers/utils.js  — AES-CBC 加解密 (CryptoJS)              │
│  helpers/config.js — 密钥: key='0132456789ABCDEF'           │
│                      iv ='0132456789ABCDEF'                 │
│                                                             │
│  config/plugins.js — Redis: 127.0.0.1:6379 db:0            │
└────────────────────────────────────────────────────────────┘
```

### 签名生成与验证时序图

```
前端 (Vue 3)                                          Strapi (interception)          Redis
    │                                                       │                         │
    │  页面加载时:                                           │                         │
    │  1. nanoid() 生成 24位随机串                           │                         │
    │  2. JSON = {name:'bag', random:'XKJQ9M...'}           │                         │
    │  3. AES-CBC 加密 → sing 值                             │                         │
    │  4. 写入 httpConfig.headers.sing                       │                         │
    │                                                       │                         │
    │  ── HTTP Request ──────────────────────────────────────>│                         │
    │     Header: sing = "U2Fs...加密串"                      │                         │
    │                                                       │                         │
    │                                                       │── GET sing 值 ──────────>│
    │                                                       │<── null (不存在) ────────│
    │                                                       │                         │
    │                                                       │── AES 解密 sing          │
    │                                                       │   → {name:'bag',         │
    │                                                       │      random:'XKJQ9M..'} │
    │                                                       │                         │
    │                                                       │── 校验 name === 'bag' ✓  │
    │                                                       │                         │
    │                                                       │── SET sing值 = 1 ───────>│
    │                                                       │── EXPIRE 600秒 ─────────>│
    │                                                       │                         │
    │                                                       │── next() 放行            │
    │  <── HTTP Response (正常数据) ──────────────────────────│                         │
    │                                                       │                         │
    │                                                       │                         │
    │  ── 同一 sing 值再次请求 ──────────────────────────────>│                         │
    │                                                       │── GET sing 值 ──────────>│
    │                                                       │<── "1" (已存在) ─────────│
    │                                                       │                         │
    │  <── 403 "signature exists" ──────────────────────────│                         │
    │                                                       │                         │
```

### 前端签名生成

**入口**：`src/app/main.js:19-21`

```js
// main.js
import { iv, key } from "@/app/config/index.js";

plugins.useApisPlugin.httpConfig = {
    headers: {
        'sing': helpers.encrypt(
            JSON.stringify({ name: 'bag', random: helpers.nanoid() }),
            iv, key
        )
    },
}
```

**签名构成**：

| 字段 | 值 | 来源 |
|------|-----|------|
| `name` | `'bag'` | 固定值，后端校验用 |
| `random` | 24 位随机字符串 | `nanoid(customAlphabet('A-Z0-9', 24))` |

**加密算法**：`helpers/index.js:encrypt()`
- 算法：AES-CBC
- 填充：PKCS7
- 密钥：`0132456789ABCDEF`（16 字节）
- IV：`0132456789ABCDEF`（16 字节）
- 库：CryptoJS（前端）

**密钥配置**：`src/app/config/index.js`

```js
const { iv, key } = getCrypto({ iv: '0132456789ABCDEF', key: '0132456789ABCDEF' })
```

`getCrypto` 将字符串转换为 `CryptoJS.enc.Utf8.parse()` 后的 WordArray 对象。

**签名注入方式**：

`ApisPlugin`（`src/app/plugins/apis-plugin/index.js`）在每次调用 `api.httpGet` / `api.httpPost` 时，将 `this.httpConfig` 展开合并到请求配置中：

```js
api.httpGet = (params, config) =>
    ctx.http.httpGet(api.url, params, { ...config, ...this.httpConfig })
```

### 后端签名验证 (interception 中间件)

**文件**：`strapi5/src/middlewares/interception.js`

**注册位置**：`strapi5/config/middlewares.js` 中间件链末尾 `'global::interception'`

**验证流程**：

```
请求到达
  │
  ├── URL 是否以 API prefix 开头？
  │     ├── 否 → next() 直接放行（非 API 请求不校验）
  │     └── 是 ↓
  │
  ├── header 中是否有 sing？
  │     ├── 否 → 403 "missing sing signature"
  │     └── 是 ↓
  │
  ├── Redis GET(sing值)：是否已使用？
  │     ├── 已存在 → 403 "signature exists"（防重放）
  │     └── 不存在 ↓
  │
  ├── AES 解密 sing 值
  │     ├── 解密失败或 name !== 'bag' → 403 "invalid signature"
  │     └── 解密成功且 name === 'bag' ↓
  │
  ├── Redis SET(sing值, 1) + EXPIRE 600秒
  │
  └── next() 放行
```

**解密实现**：`strapi5/src/helpers/utils.js:aesDecrypt()`
- 与前端使用相同的 AES-CBC / PKCS7 配置
- 密钥/IV 定义在 `strapi5/src/helpers/config.js`，值同为 `0132456789ABCDEF`
- 解密后自动 JSON.parse 返回对象

### Redis 防重放机制

| 项 | 值 |
|----|----|
| Redis 地址 | `127.0.0.1:6379`，db `0` |
| Key | 加密后的 sing 原文（即 HTTP Header 中的完整密文） |
| Value | `1` |
| TTL | 600 秒（10 分钟） |

**工作原理**：

1. 每个 `sing` 值中包含 `nanoid()` 生成的随机串，确保每次生成的签名密文唯一
2. 签名首次使用后，密文作为 key 存入 Redis
3. 10 分钟内相同密文再次请求 → Redis 查到已存在 → 返回 403
4. 10 分钟后 Redis key 过期自动删除

> **代码注释标注 TTL 为"1分钟过期"，但实际 `expire` 参数为 `60 * 10 = 600` 秒（10 分钟）**。以代码为准。

### alova responded 事件体系

**文件**：`src/packages/http/request.js`

alova 实例的 `responded` 钩子是所有 API 响应的统一出口：

```js
async responded(response) {
    const contentType = response.headers.get("content-type");
    if (response.status >= 200 && response.status < 300
        && contentType?.indexOf("application/json") !== -1) {
        // 成功：2xx + JSON
        const json = await response.json();
        emitter.emit('API:SUCCESS', { json, response });
        return Promise.resolve(json);
    } else {
        // 失败：非 2xx 或非 JSON
        const text = await response.text();
        emitter.emit('API:REQUEST', { text, response });
        return Promise.reject(response);
    }
}
```

| 场景 | 触发事件 | 返回值 |
|------|---------|--------|
| HTTP 2xx 且 Content-Type 为 JSON | `API:SUCCESS` | `Promise.resolve(json)` |
| HTTP 非 2xx 或非 JSON 响应 | `API:REQUEST` | `Promise.reject(response)` |

### EventEmitter 事件总线

**文件**：`src/packages/middleware/index.js`

自定义事件总线，支持**串行**和**并行**两种事件分发模式：

| 事件名 | 执行模式 | 用途 |
|--------|---------|------|
| `API:SUCCESS` | serial (默认) | API 请求成功 |
| `API:ERROR` | serial (默认) | API 异常 |
| `API:REQUEST` | **parallel** | API 请求失败/非 JSON 响应 |
| `ROUTER:BEFORE` | **serial** | 路由守卫（前置） |
| `ROUTER:AFTER` | serial (默认) | 路由守卫（后置） |
| `APP:INIT` | serial (默认) | 应用初始化 |
| `APP:LOGOUT` | serial (默认) | 用户登出 |

**业务层订阅**（`src/app/main.js`）：

```
API:REQUEST  → 解析错误信息，通过 naive-ui message 展示给用户
ROUTER:BEFORE → 路由守卫放行 next()
APP:LOGOUT   → 清除 token (lscache.set('token', null))，跳转登录页
```

### 两套体系的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                         前端 Vue 3                               │
│                                                                  │
│   ┌──────────────────────┐      ┌──────────────────────────┐    │
│   │   alova (request.js) │      │ LargeUploadFile (axios)  │    │
│   │   baseURL: /api      │      │ baseURL: /bigfile        │    │
│   │   携带 sing 头       │      │ 不携带 sing 头           │    │
│   │   ↓                  │      │ ↓                        │    │
│   │   responded 钩子     │      │ 独立 Promise 回调        │    │
│   │   → EventEmitter     │      │ → lscache 断点记录       │    │
│   └─────────┬────────────┘      └────────────┬─────────────┘    │
│             │                                │                   │
└─────────────┼────────────────────────────────┼───────────────────┘
              │                                │
              ▼                                ▼
┌─────────────────────────┐    ┌───────────────────────────────┐
│  Strapi 5 (/api/*)      │    │  大文件服务 (/bigfile/*)       │
│  interception 中间件     │    │  无签名校验                   │
│  ├ sing 头校验           │    │  ├ 接收分片                   │
│  ├ AES 解密              │    │  ├ 按 fileMd5 暂存            │
│  └ Redis 防重放          │    │  └ 合并文件                   │
└─────────────────────────┘    └───────────────────────────────┘
```

**关键区别**：

| 维度 | API 请求 (`/api/*`) | 大文件上传 (`/bigfile/*`) |
|------|--------------------|-----------------------|
| HTTP 库 | alova (fetch) | axios |
| 签名校验 | 是（sing 头 + Redis） | 否 |
| 响应处理 | responded → EventEmitter | 独立 Promise.then/catch |
| 状态持久化 | 无 | lscache（断点续传记录） |
| 进度追踪 | 无 | onUploadProgress 回调 |
| 取消支持 | 无 | axios CancelToken |
