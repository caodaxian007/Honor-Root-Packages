# Honor-Root-Packages

荣耀 GhostLock 通用提权壳（App）专用的 **.frp 物料包库**。主程序仓库：[Honor-Root-43499](https://github.com/caodaxian007/Honor-Root-43499)。

- 所有 `.frp` 均按 **SHA-256 去重**后挂在 Release `packages-v1` 附件里；不再跨 release 重复挂同名/同内容包。
- 包格式：`fne-rootpkg` v1（`format_version=1`，10 项 payload，`sh fne_local.sh`，WORKDIR `/data/local/tmp/ksu_fne`）。
- 本仓库只存放 App 在线包库抓取的物料，**不包含 App 源码/APK**（在 Honor-Root-43499）。
- 4.19 内核包 `MT6771-4.19.191.frp` 亦收录于此（`runnable=false`，未真机验证，live 有 panic 风险，App 内需 precheck + 二次确认）。
- 风险声明：提权包仅供自有设备安全研究，使用后果自负。

---

## 许可证

本仓库原创 README、包清单与目录组织采用 AGPL-3.0；所收录 `.frp` 内含的上游/社区二进制物料各遵其原许可。

本仓库**原创源码、脚本、打包配置与文档**采用 [AGPL-3.0](LICENSE)（GNU Affero General Public License v3.0）授权：允许自由使用、修改与分发；若分发衍生作品或通过网络向用户提供修改后的程序交互，须同样以 AGPL-3.0 公开完整对应源码。

- **第三方物料除外**：仓库内来自上游或社区的 ELF、`.frp`、`.ko`、APK、固件镜像、偏移表及上游代码片段，版权归各自原作者，仍遵循其原许可证，**不受本仓库 AGPL 授权覆盖**。
- **不追溯**：本次变更自本提交起生效，此前已发布的版本仍按发布时的许可证有效。
- **合规边界**：仅限自有设备的授权安全研究；开源许可证不构成对任何用途合法性的保证，使用后果自负。
