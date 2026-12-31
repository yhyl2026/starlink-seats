# starlink-seats

星链 STARLINK · 12 星座座 安装包发布仓（公开）。

- **版本清单**：`version.json`（启动器与单座下载页都读这个）
  - raw: https://raw.githubusercontent.com/yhyl2026/starlink-seats/main/version.json
- **安装包**：GitHub Releases，tag 规则 `<seatId>-v<版本>`，附件名 `<ProductName>-Setup-<版本>.exe`
  - 例：`scorpio-v0.4.0` → `ScorpioDeck-Setup-0.4.0.exe`
- **发布方式**：在 星链 项目里跑 `node tools/publish-seat.mjs <seatId> <安装包.exe> [--notes "更新说明"] [--mirror <加速前缀>]`
- 打包规范：见星链工作区 `星链_星座座打包规范_v1.md`
