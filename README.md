# qx-rules

Quantumult X 自控规则，由 QX 远程引用，改这里的文件后 QX 每天自动拉取生效。

| 文件 | QX 段落 | 引用地址 |
|---|---|---|
| `rewrite.conf` | `[rewrite_remote]` | `https://raw.githubusercontent.com/dantedj4/qx-rules/main/rewrite.conf` |
| `filter.list` | `[filter_remote]` | `https://raw.githubusercontent.com/dantedj4/qx-rules/main/filter.list` |

## 为什么只放这些

上游源大多还在维护（blackmatrix7、墨鱼、217heidai），直接引用即可自动更新。这里只放两类：

1. **上游已停更或已删除的** —— B站主 App 去广告。app2smile 模块停在 2023-08，墨鱼 `AdBlock/BilibiliAds.conf` 在 2026-01-17 删除，deezertidal 的 `bilibili_json.js` 已 404。
2. **上游写法 QX 不认的** —— 墨鱼 `WeiboAds.conf` 里的 `host, ...` 是 Surge 语法，QX 的 `rewrite_remote` 不解析，必须单独放分流。

## B站为什么是保守版

`rewrite.conf` 里的 B站 规则全部是 `reject` / `reject-dict`，不 MITM `grpc.biliapi.net`，也不改写 `feed/index`、`resource/show/tab`、`account/mine`、`DynAll` 的响应体。

原因是这些改写会改坏新版 B站 接口响应，表现为**视频正常（走 CDN 不受影响）但首页/动态/搜索/我的全部加载失败**。Moli-X 自己也把 `View/View` 的 protobuf 规则注释掉了，理由是“手机端简介打不开”。

代价：去不掉信息流广告，只去掉开屏、搜索默认词、活动位、贴片卡片。

## 注意

- 微博开屏去广告还需要在 QX App 内**关闭「兼容性增强」**开关，这个开关不在配置文件里。
- 不要同时引用 `fmz200/wool_scripts` 的 `weibo.snippet`：它里面有 `host-suffix, sdkapp.uve.weibo.com, reject`，和这里的 `direct` 相互矛盾。
