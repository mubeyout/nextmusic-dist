# NextMusic 分发仓库（只放安装包，不放源码）

2026-12-12 起，NextMusic 的源码仓库已全部私有。这个公开仓库只负责分发：

- **Releases**：各平台的安装包（手机 / HD 车机电视 / Linux / macOS / Windows / 服务端镜像）。
- **update.json / update-hd.json**：App「检查更新」读取的清单，经 jsDelivr 访问：
  - 手机：`https://cdn.jsdelivr.net/gh/mubeyout/nextmusic-dist@main/update.json`
  - HD：`https://cdn.jsdelivr.net/gh/mubeyout/nextmusic-dist@main/update-hd.json`

App 里的「更新源地址」填上面任一条即可（老版本默认指向已私有化的 nextmusic-release，需要手动改一次）。

发布新版本：把安装包传到对应的 Release，再改这两个 json 的 versionName / versionCode / apkUrl。
