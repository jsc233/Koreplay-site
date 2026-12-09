# Koreplay 插件市场数据

`catalog.json` 与 `packages/` 一起保存已经公开发布的安装包。每个插件的每个版本、每个架构分别归档；本体 APK 也在其中。`SHA256SUMS` 可用于离线校验。历史安装包保留，不因后续版本发布而删除。

在软件的「插件管理 → 插件市场」填写 JSON 地址：

```text
https://raw.githubusercontent.com/ingriddaleusag-dotcom/Koreplay-site/main/market/catalog.json
```

也可使用 GitHub Pages 地址：

```text
https://ingriddaleusag-dotcom.github.io/Koreplay-site/market/catalog.json
```

软件不预置这些地址。可以将整个 `market/` 下载后放到自己的 HTTP/HTTPS 服务器，填写自己的 `catalog.json` 地址；JSON 的相对下载路径仍然有效。GitHub 网页的 `blob/` 地址返回 HTML，应使用上述原始 JSON 地址。

## 数据格式

完整规范见 `catalog.schema.json`。顶层 `schemaVersion` 为 `1`，`entries` 保存本体和插件。每项有 `id`、`name`、`kind`（`host` 或 `plugin`）、`description`、`versions`。每个版本行至少包含：

```json
{
  "version": "1.0.0",
  "abi": "arm64-v8a",
  "url": "./packages/demo/1.0.0/arm64-v8a/demo-arm64-v8a-v1.0.0.koreplugin",
  "size": 12345,
  "sha256": "64 位十六进制 SHA-256",
  "publishedAt": "2026-12-07T00:00:00Z"
}
```

`url` 支持相对 JSON 的路径和完整 HTTP/HTTPS 地址。`abi` 为设备架构；通用 APK 使用 `all`。本体的 `versionCode` 取包内实际值，用于准确判断应用更新；插件按数字版本比较。`minHostApi`、`maxHostApi`、`guardSha256` 从签名插件清单读取，安装前预判兼容性，最终仍由软件原有签名和依赖检查决定。选择历史版本不代表该包适配当前本体。Android 系统安装器可能拒绝覆盖安装更低 versionCode 的 APK。

`description` 是各插件自己的功能介绍。官方目录不复制整份 Release 更新日志，也不保留 `releaseTag`、`prerelease` 这类发布内部信息。第三方市场如需补充某个版本的专属说明，可选填该版本的 `notes`；留空时界面不显示说明区。

每项可选填 `"icon": "./icons/ssh.png"`，也可以使用完整 HTTP/HTTPS 图片地址。支持 PNG、JPG/JPEG 和 GIF（包含动画）；地址相对于 `catalog.json` 解析。未填写、空值或图片加载失败时显示默认图标。图标跟随所选下载线路；自建市场把 `icons/` 与安装包一起迁移即可。图标不放在每个版本下，同一插件的各版本共用一个图标。

## 可选加速

`mirrors` 是可选的 `[{"name":"显示名称","prefix":"https://加速服务/"}]`。用户可以选择直连或输入自己的前缀。服务前缀直接放在原始 HTTP/HTTPS 地址前；软件不预置服务地址。自建服务器通常选择直连。

目录中的两个服务在 2026-12-07 已使用 HTTPS 请求市场 JSON 和完整小插件包，校验实际响应与 SHA-256。第三方服务可用性随网络和时间变化，不能保证长期可用。维护者可更新 `mirrors`，不需要修改软件。

## 维护

主仓库 `tools/ci/sync-market.py` 读取公开 Release，校验 GitHub 提供的下载大小和 SHA-256，再读取插件清单／本体元数据。新版本的文件和 JSON 放在同一次 Git 提交中；同版本、同架构出现不同内容会停止发布。默认只读取公开仓库已发布的内容。正式发布流程可额外同步一个已完成发布的新 Release，不会遍历私有历史。

所有目录都是普通 Git 文件，GitHub 单文件 100 MiB 限制由发布脚本在写入前检查。安装包超过限制时同步明确失败，需先调整分发方案；不会提交占位文件或将下载页面冒充安装包。

官方默认图标源文件保存在主仓库 `tools/market/icons/`，同步脚本同时复制到 `market/icons/`，只为尚未配置图标的对应条目补上相对路径；目录中维护者已经设置的 `icon` 不会被覆盖。新增插件没有默认图标也能正常发布和安装。
