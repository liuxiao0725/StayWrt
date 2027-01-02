# HopeWrt｜RE-CP-03 专用 ImmortalWrt 自动编译项目

<p align="center">
  <strong>为京东云「百里」RE-CP-03（MT7986A）打造的定向固件构建方案</strong><br>
  面向希望获得可控、精简、易维护路由系统的进阶用户
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-MediaTek%20Filogic-blue?style=flat-square" alt="MediaTek Filogic">
  <img src="https://img.shields.io/badge/Target-JDCloud%20RE--CP--03-green?style=flat-square" alt="RE-CP-03">
  <img src="https://img.shields.io/badge/Base-ImmortalWrt-orange?style=flat-square" alt="ImmortalWrt">
  <img src="https://img.shields.io/badge/Build-GitHub%20Actions-black?style=flat-square" alt="GitHub Actions">
</p>

**HopeWrt** 是一个围绕京东云百里 RE-CP-03 路由器整理的自动化固件构建项目。项目以 ImmortalWrt 为系统基础，通过 GitHub Actions 自动拉取源码、配置目标设备与软件包、执行编译，并对最终生成的 ITB 固件进行检查和归档。

本仓库主要保存构建流程、设备目标配置和软件包集成方式；它不是一个独立维护的完整 OpenWrt/ImmortalWrt 源码分支，也不是下载后即可直接刷入的预编译固件。

> **当前分支：`hopewrt-6.18`**  
> 本分支用于推进 RE-CP-03 平台的 6.18 内核构建适配。分支名称代表本项目的开发目标，不应单独作为固件内核版本证明；每次构建实际使用的源码提交、内核版本和最终镜像，均应以该次 Actions 日志及产物元数据为准。

---

## 一、项目定位

这个项目不是追求把所有插件都塞进固件，而是以指定硬件为中心，提供一套相对明确、可重复执行、便于检查的固件构建流程。

主要目标：

- **设备明确**：只针对京东云百里 RE-CP-03 设备配置构建目标，避免误生成其他机型的镜像。
- **系统基础清晰**：使用 ImmortalWrt 作为固件系统基础，尽量沿用上游的系统框架和软件包体系。
- **常用功能预集成**：将常用 LuCI 管理界面、主题、应用商店、网络管理及远程访问组件纳入构建配置。
- **自动化构建**：通过 GitHub Actions 完成源码准备、软件包配置、编译、镜像检查和产物上传。
- **构建结果可追溯**：成功构建时保存源码提交信息、配置差异、镜像清单及构建日志；失败时上传诊断日志，方便定位问题。
- **优先保证适配与稳定**：内核、驱动、设备树、分区布局和引导链必须与目标设备匹配，不能只看版本号或软件包数量。

## 二、使用谁的源码

| 组成部分 | 来源 / 上游 | 在项目中的作用 |
| --- | --- | --- |
| 基础固件系统 | [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) | 提供 OpenWrt 系统基础、目标平台、内核构建体系和软件包框架 |
| 设备目标 | ImmortalWrt 的 MediaTek Filogic 平台配置 | 选择 `mediatek/filogic` 下的 `jdcloud_re-cp-03` 设备目标 |
| Argon 主题 | [jerrykuku/luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon) | LuCI 管理界面主题 |
| iStore | [linkease/istore](https://github.com/linkease/istore) | LuCI 软件包管理与应用商店界面 |
| Nikki | [nikkinikki-org](https://github.com/nikkinikki-org) | 网络代理管理组件及其 LuCI 界面 |
| DDNSTO | [linkease/nas-packages](https://github.com/linkease/nas-packages) 及对应 LuCI 软件包仓库 | 远程访问 / 内网穿透相关组件 |

**关于源码版本：**仓库原有构建说明记录了 ImmortalWrt 的 `openwrt-25.12` 源码线。由于上游分支和构建工作流可能继续调整，请以当前分支 `.github/workflows/build.yml` 中实际检出的仓库、分支或提交为最终依据。不要把本项目仓库误认为 ImmortalWrt 官方源码仓库，也不要把第三方插件仓库说成系统源码来源。

## 三、适配硬件与固件格式

| 项目 | 配置 |
| --- | --- |
| 设备名称 | 京东云百里 / JDCloud RE-CP-03 |
| SoC | MediaTek MT7986A |
| 平台 | MediaTek Filogic |
| OpenWrt 目标 | `mediatek/filogic` |
| 设备 Profile | `jdcloud_re-cp-03` |
| 预期固件格式 | ITB（Sysupgrade 镜像） |
| 构建方式 | GitHub Actions 云端自动编译 |

本项目的设备选择配置为：

```text
CONFIG_TARGET_mediatek=y
CONFIG_TARGET_mediatek_filogic=y
CONFIG_TARGET_mediatek_filogic_DEVICE_jdcloud_re-cp-03=y
```

**重要：**同属 MT7986A 或 Filogic 平台，不代表不同路由器可以通刷。设备树、闪存类型、分区布局、U-Boot 和升级机制都可能不同。请只使用明确针对 RE-CP-03 且经过核对的镜像。

## 四、预集成软件与功能

以下是当前构建配置中明确选择的软件包。软件包能否成功进入最终镜像，还需要以对应构建日志和产物为准。

### 1. LuCI 管理界面与视觉主题

- **LuCI**：基于 Web 的路由器管理界面。
- **Argon（luci-theme-argon）**：提供更现代化的管理界面主题。
- **简体中文语言包**：包含 LuCI 基础界面、Firewall 等相关中文翻译。

### 2. iStore 应用商店

- **iStore（luci-app-store）**：提供图形化的软件包 / 应用管理入口。
- 具体可安装应用取决于软件源、架构兼容性和依赖关系。
- 第三方软件源并非全部由本项目维护，安装前应确认来源与兼容性。

### 3. Nikki 网络代理管理

- **nikki**
- **luci-app-nikki**
- **luci-i18n-nikki-zh-cn**

Nikki 提供网络代理相关的管理能力及 LuCI 操作界面。实际可用的协议、内核能力和配置选项取决于 Nikki 版本、依赖包、设备内核及用户自己的配置文件。

本项目预选 Nikki 软件包，不代表项目提供代理订阅、节点或任何网络服务，也不意味着首次启动后已经替用户配置好代理。

### 4. DDNSTO 远程访问

- **ddnsto**
- **luci-app-ddnsto**

DDNSTO 用于远程访问相关场景，具体功能与可用性取决于服务端账号、网络环境和上游软件包版本。使用前请阅读对应项目的官方说明。

### 5. 基础依赖与系统组件

当前配置还选择了以下基础组件：

- `ca-bundle`：常用 CA 根证书集合。
- `curl`：命令行网络传输工具。
- `block-mount`：块设备挂载相关组件。
- `luci-compat`：为部分 LuCI 应用提供兼容支持。

这些组件属于系统基础能力或应用依赖，不应理解为独立的完整功能套件。

## 五、适合哪些用户

**比较适合：**

- 使用京东云百里 RE-CP-03，想自行构建或维护固件的用户。
- 熟悉 OpenWrt / ImmortalWrt，愿意查看构建日志、核对配置和验证镜像的进阶用户。
- 希望在固件中预集成 Argon、iStore、Nikki、DDNSTO 等常用组件的用户。
- 想通过 GitHub Actions 自动编译，而不是每次都在本地搭建完整编译环境的用户。
- 愿意在刷机前确认设备型号、内核、分区和引导兼容性的测试者。

**不太适合：**

- 只想下载一个镜像、不愿意核对设备型号和刷机风险的初学者。
- 使用其他型号路由器、希望直接通刷的用户。
- 需要厂商官方售后、长期商业维护或明确稳定性承诺的生产环境。
- 希望固件开箱即用、且不愿自行配置代理、DDNS 或第三方应用的用户。

## 六、如何自动编译

1. Fork 或复制本仓库，并确认使用的是 `hopewrt-6.18` 分支。
2. 在 GitHub 仓库页面打开 **Actions**，按提示启用工作流。
3. 选择对应的 RE-CP-03 构建工作流，点击 **Run workflow**（如果工作流支持手动触发）。
4. 等待构建完成，进入本次运行页面查看日志。
5. 构建成功后，在 Artifacts 中下载 `re-cp-03-immortalwrt-itb`。
6. 核对镜像文件名、目标设备、源码提交、配置差异和校验信息，再决定是否进行升级。

### 构建产物

成功构建时，工作流会尝试归档：

- RE-CP-03 对应的 ITB 镜像；
- `sha256sums` 校验文件；
- `immortalwrt-commit.txt` 源码提交记录；
- `diffconfig.txt` 本次构建配置差异；
- `image-list.txt` 镜像文件清单；
- `build.log` 编译日志。

构建失败时，工作流会尝试上传诊断信息，便于排查源码下载、软件包依赖、内核配置或编译阶段的问题。产物保留时间以工作流中的 Actions 配置为准。

## 七、关于 6.18 内核分支

Linux 6.18 适配是本分支的重要开发方向，但**内核版本升级不等于设备适配自动完成**。对于 RE-CP-03，至少需要关注：

- MT7986A 平台相关驱动是否正常；
- 以太网、交换芯片、无线驱动和设备树是否匹配；
- BPF、NETKIT 等内核配置与相关组件依赖是否完整；
- 闪存识别、分区布局、挂载和升级流程是否正常；
- U-Boot 能否正确识别并启动生成的 ITB 镜像；
- 首次启动后的 LAN、DHCP、Wi-Fi、LuCI 和基本网络功能是否正常。

因此，构建成功只代表编译流程完成，不代表已经通过真实设备启动和稳定性验证。请不要仅凭 Actions 显示绿色就直接刷入日常使用设备。

## 八、刷机与使用提醒

1. 刷机前确认设备确实为 **京东云百里 RE-CP-03**，不要仅凭外观或 SoC 型号判断。
2. 确认产物为本项目对应的 ITB 镜像，并核对文件名和 SHA256。
3. 提前了解当前设备的 U-Boot、分区布局、恢复方式及升级限制。
4. 重要配置和数据请提前备份；测试新内核时，建议先准备可靠的恢复方案。
5. 不要在构建失败、镜像缺失、目标设备不匹配或校验异常时刷机。
6. 第三方软件包和软件源可能发生变化，依赖不满足时应先解决构建问题，不要忽略错误继续使用。

## 九、项目边界与免责声明

- 本项目是个人 / 社区性质的固件构建与适配工作，不代表京东云、ImmortalWrt 或任何第三方软件作者。
- ImmortalWrt 及各第三方软件包均由其上游项目维护，相关版权和许可证以各自仓库为准。
- 本仓库不提供代理节点、订阅服务、DDNSTO 账号或第三方应用服务。
- 固件适配状态会随源码、内核、驱动和软件包更新而变化。
- 使用者应自行确认设备兼容性并承担刷机、配置变更及数据丢失等风险。

## 十、上游项目与致谢

感谢以下项目及其维护者提供的系统基础和软件包：

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
- [Argon Theme](https://github.com/jerrykuku/luci-theme-argon)
- [iStore](https://github.com/linkease/istore)
- [Nikki](https://github.com/nikkinikki-org)
- [DDNSTO / nas-packages](https://github.com/linkease/nas-packages)

HopeWrt 的目标，是把适合 RE-CP-03 的设备配置、常用软件集成和自动化构建流程整理在一起，让固件构建过程更清楚、结果更容易核对，也让后续维护和问题定位有据可查。

---

<p align="center">
  <sub>HopeWrt · RE-CP-03 · ImmortalWrt Build Project</sub>
</p>
