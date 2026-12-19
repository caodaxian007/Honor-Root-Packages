# Honor-Root-Packages

荣耀 GhostLock 通用提权壳（App）专用的 **.frp 物料包库**。主程序仓库：[Honor-Root-43499](https://github.com/caodaxian007/Honor-Root-43499)。

- 所有 `.frp` 均按 **SHA-256 去重**后挂在 Release `packages-v1` 附件里；不再跨 release 重复挂同名/同内容包。
- 包格式：`fne-rootpkg` v1（`format_version=1`，10 项 payload，`sh fne_local.sh`，WORKDIR `/data/local/tmp/ksu_fne`）。
- 本仓库只存放 App 在线包库抓取的物料，**不包含 App 源码/APK**（在 Honor-Root-43499）。
- 4.19 内核包 `MT6771-4.19.191.frp` 亦收录于此（`runnable=false`，未真机验证，live 有 panic 风险，App 内需 precheck + 二次确认）。
- 风险声明：提权包仅供自有设备安全研究，使用后果自负。
