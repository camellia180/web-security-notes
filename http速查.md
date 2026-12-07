# HTTP 速查表（渗透向整理版）

> 来源：你桌面上的 http速查.txt（W3Schools 中文版状态码 + HTTP 方法）。
> 本版做了三件事：①整理成 Markdown 表格 ②修正原文里几处不准确的说法 ③补上原文没有、但打 CTF / 做渗透天天要用的部分（请求头、编码、状态码技巧）。

---

## 一、HTTP 是什么

HTTP 是客户端和服务器之间的**请求—响应**协议：浏览器发一个请求，服务器回一个响应。响应里带状态码（这次成没成）、响应头（元信息）和响应体（内容）。

一句话记忆状态码分类：

| 段 | 含义 | 口诀 |
|---|---|---|
| 1xx | 信息，请求已收到，继续 | 等着 |
| 2xx | 成功 | 成了 |
| 3xx | 重定向，要再去别处 | 换个地方 |
| 4xx | 客户端错（你请求有问题） | 你的错 |
| 5xx | 服务端错（它自己崩了） | 它的错 |

---

## 二、请求和响应长什么样（原文没有，补上）

一个请求由三部分组成：

```http
POST /login.php HTTP/1.1          ← 请求行：方法 路径 版本
Host: target.com                  ← 请求头
Content-Type: application/x-www-form-urlencoded
Content-Length: 27

username=admin&password=123       ← 请求体（GET 没有体，参数在 URL 里）
```

一个响应也是三部分：

```http
HTTP/1.1 302 Found                ← 状态行：版本 状态码 原因短语
Location: /admin/                 ← 响应头
Set-Cookie: PHPSESSID=abc; path=/

<html>...</html>                  ← 响应体
```

### 安全相关的常见请求头

| 头 | 作用 | 渗透里怎么用 |
|---|---|---|
| Host | 目标域名 | 改 Host 试虚拟主机、SSRF、密码重置投毒 |
| X-Forwarded-For | 代理链上的真实 IP | 伪造 127.0.0.1 绕内网限制（只认这个头时） |
| X-Real-IP / Client-IP | 同上，不同反代写法 | 逐个试，看哪个被后端信任 |
| Referer | 从哪跳来的 | 绕过基于来源的检查、SSRF 探测、CSRF 的弱校验 |
| Origin | 跨域请求的来源 | 判断 CORS 配置，配合 Access-Control-Allow-Origin |
| Cookie | 会话凭证 | 越权、会话固定、XSS 偷 cookie（HttpOnly 则读不到） |
| Authorization | 认证信息 | Basic / Bearer JWT，改 alg、改 payload |
| Content-Type | 体的格式 | 改 multipart 绕上传检测、改 json 触发不同解析 |
| Content-Length | 体的字节数 | 请求走私（与 Transfer-Encoding 冲突） |
| Transfer-Encoding: chunked | 分块传输 | 请求走私主力头 |
| User-Agent | 客户端标识 | 改 UA 进后台、绕 WAF、命令执行里被拼进日志 |
| Range | 取文件的一部分 | 读大文件、206/416 判断文件存在与大小 |
| X-Original-URL / X-Rewrite-URL | 部分框架的路径覆盖 | 403 绕过经典头 |
| X-HTTP-Method-Override | 方法覆盖 | 405 时改成 DELETE/PUT 再试 |

---

## 三、状态码全表

### 1xx 信息

| 码 | 含义 | 渗透视角 |
|---|---|---|
| 100 Continue | 服务器收到请求头，客户端可以继续发体 | 请求走私的经典利用点（发 100 后不发送体） |
| 101 Switching Protocols | 按 Upgrade 头切换协议 | WebSocket 升级，测 ws 接口 |
| 102 Processing | 处理中（WebDAV） | 少见 |
| 103 Early Hints | 提前给资源提示 | 少见 |

### 2xx 成功

| 码 | 含义 | 渗透视角 |
|---|---|---|
| 200 OK | 请求成功，后面是内容 | 最常见；**软 404** 也是 200，要看内容判断 |
| 201 Created | 资源创建成功 | 上传、注册、建资源成功的标志 |
| 202 Accepted | 已接受，尚未处理完 | 异步任务、队列，可能后端还在跑 |
| 203 Non-Authoritative Information | 返回的是副本/被改过的元信息 | 少见 |
| 204 No Content | 成功但**没有响应体**，浏览器不刷新页面 | 删除接口、探测接口存活 |
| 205 Reset Content | 成功，要求客户端重置表单 | 少见 |
| 206 Partial Content | 返回了 Range 请求的一部分 | 断点续传；读文件时用来判断长度 |
| 207 Multi-Status | 批量操作的部分结果（WebDAV） | WebDAV 探测 |
| 208 Already Reported | 已在前面报过（WebDAV） | 少见 |
| 226 IM Used | 增量更新 | 少见 |

### 3xx 重定向

| 码 | 含义 | 渗透视角 |
|---|---|---|
| 300 Multiple Choices | 多个可选资源 | 少见 |
| 301 Moved Permanently | 永久跳转 | 浏览器会缓存；跳转目标可测开放重定向 |
| 302 Found | 临时跳转 | **登录成功/失败的判定标准**；开放重定向；OAuth 跳转 |
| 303 See Other | 去另一个 URL 用 GET 取结果 | POST 后跳转 |
| 304 Not Modified | 缓存还有效，不返回体 | 缓存投毒、判断资源是否变化 |
| 305 Use Proxy | 应通过代理访问 | 基本废弃 |
| 306 Unused | 已废弃 | 不用管 |
| 307 Temporary Redirect | 临时跳转，**保持原方法和 body** | 与 302 的区别要记牢 |
| 308 Permanent Redirect | 永久跳转，保持方法和 body | 同 307，但会被缓存 |

> 关键区别：301/302 被浏览器实现成“把 POST 改成 GET 再跳”，307/308 则原样重发。写跳转绕过、CSRF、OAuth 时这个区别会坑人。

### 4xx 客户端错误

| 码 | 含义 | 渗透视角 |
|---|---|---|
| 400 Bad Request | 服务器看不懂请求 | 请求走私、畸形包、编码错误 |
| 401 Unauthorized | 需要认证（没登录/凭证错） | 爆破、JWT 失效、Basic 认证 |
| 402 Payment Required | 保留 | 基本不用 |
| 403 Forbidden | 拒绝访问 | **路径绕过重灾区**：`../`、`//`、`%2f`、`;`、`.json`、大小写、X-Original-URL |
| 404 Not Found | 找不到 | 目录爆破的“不存在”基准；注意软 404 会伪装成 200 |
| 405 Method Not Allowed | 方法不允许 | 换方法、X-HTTP-Method-Override 试 PUT/DELETE |
| 406 Not Acceptable | 响应格式客户端不接受 | 改 Accept 头 |
| 407 Proxy Authentication Required | 需要代理认证 | 代理场景 |
| 408 Request Timeout | 等请求超时 | 慢速攻击、连接保持 |
| 409 Conflict | 冲突（如重复创建） | 竞态条件、重复提交 |
| 410 Gone | 资源已永久不存在 | 与 404 区分，历史接口 |
| 411 Length Required | 必须带 Content-Length | 请求走私 |
| 412 Precondition Failed | 前置条件不满足 | 条件请求、缓存 |
| 413 Content Too Large | 请求体太大 | **WAF 绕过**：大 body 打爆检测；上传大小限制 |
| 414 URI Too Long | URL 太长 | 同 413，用超长 URL 绕 WAF；也用于探测长度限制 |
| 415 Unsupported Media Type | 不支持的媒体类型 | 改 Content-Type 试解析差异 |
| 416 Range Not Satisfiable | Range 范围不合法 | 判断文件大小、读文件边界 |
| 417 Expectation Failed | Expect 头无法满足 | 少见 |
| 418 I'm a teapot | 我是茶壶（玩笑码） | 有些 WAF/蜜罐会回它 |
| 421 Misdirected Request | 请求发错了主机 | 多域名/HTTP2 |
| 422 Unprocessable Entity | 语法对但语义错 | 参数校验、注入被拦 |
| 423 Locked | 资源被锁（WebDAV） | 少见 |
| 424 Failed Dependency | 依赖的操作失败（WebDAV） | 少见 |
| 425 Too Early | 过早的重放请求 | TLS 1.3 0-RTT |
| 426 Upgrade Required | 要求升级协议 | 强制 HTTPS/WebSocket |
| 428 Precondition Required | 要求条件请求 | 防并发覆盖 |
| 429 Too Many Requests | 请求太多，被限速 | 爆破节奏、限速绕过（改 IP 头、换会话） |
| 431 Request Header Fields Too Large | 请求头太大 | 绕 WAF、打爆 header 解析 |
| 451 Unavailable For Legal Reasons | 因法律原因不可用 | 少见 |

### 5xx 服务器错误

| 码 | 含义 | 渗透视角 |
|---|---|---|
| 500 Internal Server Error | 服务器内部错误 | **报错注入**、文件读取崩溃、源码泄露的入口；也是“源码不可读”的保护信号 |
| 501 Not Implemented | 不支持该功能 | 方法探测 |
| 502 Bad Gateway | 网关从上游收到无效响应 | 反代/上游挂了；SSRF 打内网时常见 |
| 503 Service Unavailable | 服务暂不可用（过载/维护） | 压测、拒绝服务 |
| 504 Gateway Timeout | 网关超时 | SSRF 探测内网端口（超时=端口过滤） |
| 505 HTTP Version Not Supported | HTTP 版本不支持 | 少见 |
| 506 Variant Also Negotiates | 内容协商配置错 | 少见 |
| 507 Insufficient Storage | 存储不足（WebDAV） | 少见 |
| 508 Loop Detected | 检测到循环（WebDAV） | 少见 |
| 510 Not Extended | 需要扩展 | 少见 |
| 511 Network Authentication Required | 需要网络认证（Portal） | 公共 WiFi 门户 |

---

## 四、HTTP 方法

| 方法 | 作用 | 渗透视角 |
|---|---|---|
| GET | 取数据，参数在 URL | 注入、XSS、越权的主力；会进日志和历史 |
| POST | 提交数据，参数在 body | 登录、上传、注入；也照样进日志 |
| PUT | 上传/覆盖资源 | 任意文件写入（WebDAV、S3） |
| DELETE | 删除资源 | 越权删除 |
| HEAD | 只要响应头，不要体 | 盲测资源是否存在、看 Content-Length |
| OPTIONS | 问支持哪些方法 | 看 `Allow` 头，找 PUT/DELETE |
| PATCH | 局部更新 | 越权改字段、批量赋值 |
| TRACE | 回显请求 | XST（跨站追踪），多数已关 |
| CONNECT | 建隧道 | 代理滥用、SSRF |

> 405 时先看 `Allow` 头，再试 `X-HTTP-Method-Override: PUT`。

---

## 五、GET 与 POST 对比（含原文需要修正的地方）

| 维度 | GET | POST |
|---|---|---|
| 参数位置 | URL 查询串 | 请求体 |
| 后退/刷新 | 无害 | 可能重复提交（浏览器会提示） |
| 书签 | 可收藏 | 不可收藏 |
| 缓存 | 可被缓存 | 默认不缓存 |
| 历史记录 | 参数留在历史里 | 参数不进历史（但**会进服务器日志**） |
| 长度限制 | 受浏览器/服务器限制（常见 2KB~8KB） | 协议上无限制，受服务器配置限制 |
| 数据类型 | URL 里只能是编码后的字节 | 可传二进制（multipart） |
| 安全性 | 明文在 URL，易泄露 | **不比 GET 安全**，只是不显示在地址栏 |

**原文三处要改：**

1. “POST 比 GET 更安全”——错。两者都是明文（除非 HTTPS），POST 的参数照样进 access.log、照样能被抓包。安全取决于 TLS、鉴权和输出编码，不取决于方法。
2. “URL 最大长度 2048 字符”——这不是 HTTP 协议规定，是浏览器和服务器的实现限制（IE 约 2083，Chrome 很大，nginx 默认 8K）。
3. “GET 只允许 ASCII”——URL 里确实只能出现合法字符，但任意字节都可以百分号编码后放进去，所以 GET 也能传二进制（只是很丑且易超长）。

另外 204 原文写“没有新文档，浏览器继续显示原来的文档”，准确说法是：**请求成功但没有响应体**，浏览器不改变当前页面。

---

## 六、打 CTF 最该盯的 10 个状态码

| 看到 | 先想 |
|---|---|
| 200 但内容是首页 | 软 404 / 路由回落，别当成“存在” |
| 302 跳 /admin/ | 登录成功；SQLi 的布尔判定就靠它 |
| 302 跳回 /login.php | 登录失败、未授权 |
| 403 | 路径绕过清单：`..;/`、`//`、`%2f`、`%252f`、`.json`、`X-Original-URL` |
| 404 | 爆破基准；`.php` 404 说明文件真不存在 |
| 405 | 换方法 / 方法覆盖头 |
| 500 | 报错注入、文件读取崩了、源码保护 |
| 502 / 504 | SSRF 探内网：通=502/200，不通=504 |
| 413 / 414 | WAF 绕过：超大 body / 超长 URL |
| 101 | WebSocket，去测 ws 接口 |

---

## 七、状态码在实战里的几个固定套路

### 1. 用状态码做布尔盲注

```
id=1 and 1=1   → 200（真）
id=1 and 1=2   → 500 或 302（假）
```

真假不一定要看内容，状态码、长度、跳转三者任一有稳定差异就能盲注。

### 2. 403 绕过清单（按顺序试）

```
/admin/            → 403
/admin/./          → 403
/admin//          → 200
/admin/%2e/       → 200
/admin/..;/       → 200
/admin%20/        → 200
/ADMIN/           → 200（大小写）
/admin/.json      → 200（后缀混淆）
X-Original-URL: /admin/   → 200（头覆盖）
```

### 3. 500 不一定是坏事

读 PHP 源码时回 500 且 body 为空，往往是程序在“读到 `<?php` 就自杀”，这是**源码保护**，不是漏洞；但报错注入、反序列化、模板报错也会回 500，要分开看。

### 4. 304 与缓存

带 `If-None-Match` / `If-Modified-Since` 请求，回 304 说明缓存命中。缓存投毒、CDN 绕过都绕不开它。

### 5. 413 / 414 与 WAF

WAF 通常有检测长度上限，超长 body（413）或超长 URL（414）会直接放行到后端。这是绕 WAF 的常用招，不是让你真去传 10MB。

---

## 八、URL 与编码速记

| 写法 | 含义 |
|---|---|
| `%20` | 空格 |
| `+` | 查询串里的空格（form 编码） |
| `%2f` | `/` |
| `%2e%2e%2f` | `../` |
| `%252f` | 双重编码后的 `%2f`（过滤器只解一次时有效） |
| `%00` | 空字节（PHP 5 时代截断，现代无效） |
| `%09` / `%0a` / `%0d` | Tab / 换行 / 回车，命令里当空格 |
| `%3c%3e` | `<>` |

要点：**过滤器解码几次，你就编几次**。只解一次用 `%2f`，解两次用 `%252f`；路径穿越被拦时先试 `%2e%2e%2f`。

---

## 九、原文的错漏清单（对照用）

| 位置 | 原文 | 问题 |
|---|---|---|
| 204 | “没有新文档，浏览器继续显示原来的文档” | 应为“成功但无响应体” |
| 416 | 空 | 应为 Range Not Satisfiable |
| 417 | 空 | 应为 Expectation Failed |
| 306 | 保留 | 已废弃，可删 |
| GET/POST 安全性 | “POST 更安全” | 错，见第五节 |
| URL 长度 | “最大 2048” | 是实现限制，不是协议 |
| 数据类型 | “GET 只允许 ASCII” | 编码后可传任意字节 |
| 缺失 | 无 308/421~431/451/5xx 后段 | 已在本版补齐 |

---

## 十、一页速记

```
1xx 等着   2xx 成了   3xx 换地方   4xx 你错   5xx 它错
302 看登录   403 试绕过   404 做基准   405 换方法
500 找报错   502/504 探内网   413/414 绕 WAF   101 上 WS
GET 明文在 URL   POST 明文在 body   都不安全，HTTPS 才安全
```
