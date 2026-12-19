# PrometheusAlert 6.0.0（WeiHua 新增）说明与变更

> 基于 feiyu563/PrometheusAlert **v5.0.0** 源码包改造，本地版本号标为 **6.0.0（By WeiHua 新增）** 。

## 一、为什么会出现 6.0.0

上游 v5.0.0 的源码包里，页脚版本号还是 v4 时代的 `4.9.2`（`views/main.html` 里写死没改），导致页面显示 `Version 4.9.2`，和实际代码（已有 v5 的新 UI、告警路由正则、服务日志等）对不上。顺手改成 `By WeiHua 新增 Version 6.0.0`。

## 二、6.0.0 相对于 v5.0.0 的改动

### 1. 飞书群机器人签名支持（核心新增）

- 新增 `feishuSign(ts, secret)`：`sign = base64(hmac_sha256(key = timestamp + "\n" + secret, msg = ""))`
- 新增 `splitFsurl(fsurl)`：识别 `URL|secret` 写法（`|` 之后是签名密钥）
- `PostToFS` → `PostToFeiShu` / `PostToFeiShuv2` 增加 `secret` 参数；有 secret 时请求体加 `timestamp` + `sign` 两个顶层字段（v1、v2 卡片都支持）
- **开关**：`alert_router.fs_secret`（新字段）非空 → 签名；为空 → 走默认不签名。也可在 `sys_config.fsurl` 里写 `URL|secret` 生效
<img width="1500" height="1000" alt="shot_router_edit_masked-20261220004928-ptyjuim" src="https://github.com/user-attachments/assets/9416662f-7b81-44ec-9cb7-57314f78d43b" />



### 2. 告警路由界面增加「飞书签名校验 Secret」

- `alert_router` 表新增列 `fs_secret VARCHAR(255) DEFAULT ''`（启动时 `ALTER TABLE` 自动迁移，老库无损）
- `AlertRouter` 模型、`AddAlertRouter/UpdateAlertRouter`、`AlertRouterJson` 增加该字段
- `views/alertrouter_edit.html` / `views/alertrouter_add.html`：类型为 fs 时显示「飞书签名校验 Secret（留空=不签名）」输入框，其他类型隐藏

### 3. 修复「告警测试」飞书按钮

- `controllers/WebTest.go`：飞书测试分支写死的 `@244217140@qq.com` → 空字符串（之前会触发飞书 `100290 invalid user resource`）
- 测试消息里 `[PrometheusAlert](https://github.com/feiyu563/PrometheusAlert)` 超链接 → 纯文本 `PrometheusAlert`


## 三、路由与配置怎么用

### 签名开关示例（告警路由表）

| 路由    | url_or_phone | fs_secret | 结果              |
| --------- | -------------- | ----------- | ------------------- |
| owl-ops | `https://.../hook/1e2c8f53-...`             | `783bhK...`          | 带 timestamp+sign |
| owl-biz | `https://.../hook/cad0abf6-...`             | `APFgBl...`          | 带 timestamp+sign |

> 只填 url、不填 fs_secret（且 url 不带 `|secret`）→ 不签名按默认发。
> 改完 DB 或界面保存后记得 `docker restart prometheusalert`（模板/路由有内存缓存）。

### 系统设置里的默认机器人（`sys_config.fsurl`）

- 「告警测试」按钮、zabbix、gitlab 这类走全局默认通道的，读的是系统设置里的默认机器人地址
- 这个默认机器人如果开了签名校验，`fsurl` 里也要写成 `URL|secret`，否则会 19021

## 四、构建与发布



- Dockerfile 未改（golang:1.20.6-alpine3.18 编译 → alpine:3.18 运行）

## 五、改动文件清单（共 9 个）

| 文件                           | 改动                                               |
| -------------------------------- | ---------------------------------------------------- |
| controllers/feishu.go          | feishuSign / splitFsurl / 发送带 timestamp+sign    |
| controllers/prometheusalert.go | FsSecret 贯穿；fs 分支拼 url\|secret            |
| controllers/WebAlertRouter.go  | RouterFsSecret 入参                                |
| models/AlertRouter.go          | FsSecret 字段 + fs_secret 列迁移                   |
| controllers/WebTest.go         | 去写死 @ 邮箱、去超链接                            |
| controllers/gitlab.go          | 适配 PostToFeiShuv2 新参数                         |
| views/alertrouter_edit.html    | 飞书 Secret 输入框                                 |
| views/alertrouter_add.html     | 飞书 Secret 输入框                                 |
| views/main.html                | 版本号 6.0.0 + Github 链接指向 575700808，删 Gitee |
