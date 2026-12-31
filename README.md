# starlink-seats

星链 STARLINK · 12 星座座 安装包发布仓（公开）。

## 版本清单 `version.json`（启动器 / 单座下载页读这个，按顺序试）
1. https://cdn.jsdelivr.net/gh/yhyl2026/starlink-seats@main/version.json  （国内可用，发布后自动 purge）
2. https://ghproxy.net/https://raw.githubusercontent.com/yhyl2026/starlink-seats/main/version.json
3. https://api.github.com/repos/yhyl2026/starlink-seats/contents/version.json （Accept: application/vnd.github.raw）
4. https://raw.githubusercontent.com/yhyl2026/starlink-seats/main/version.json （国内常被 DNS 污染，海外直连用）

## 安装包
- GitHub Releases，tag = `<seatId>-v<版本>`，附件名 = `<ProductName>-Setup-<版本>.exe`
- 国内下载用 ghproxy 前缀：`https://ghproxy.net/` + 原始 url（`installer.mirrors[]` 里已自动带）
- 例：`scorpio-v0.4.0` → `ScorpioDeck-Setup-0.4.0.exe`

## 发布
在 星链 项目里跑：`node tools/publish-seat.mjs <seatId> <安装包.exe> [--notes "更新说明"] [--mirror <加速前缀>]... [--dry-run]`
打包规范：见星链工作区 `星链_星座座打包规范_v1.md`
