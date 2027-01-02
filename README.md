# HopeWrt 6.18｜京东云百里 RE-CP-03 专用固件构建项目

<p align="center">
  <strong>面向 JDCloud RE-CP-03（MT7986A）的 ImmortalWrt 6.18 定向构建方案</strong><br>
  以设备适配、内核能力准备和可追溯构建为重点
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-MediaTek%20Filogic-blue?style=flat-square" alt="MediaTek Filogic">
  <img src="https://img.shields.io/badge/Target-JDCloud%20RE--CP--03-green?style=flat-square" alt="RE-CP-03">
  <img src="https://img.shields.io/badge/Kernel-Linux%206.18-orange?style=flat-square" alt="Linux 6.18">
  <img src="https://img.shields.io/badge/Build-GitHub%20Actions-black?style=flat-square" alt="GitHub Actions">
</p>

**HopeWrt** 是一个针对京东云百里 RE-CP-03 路由器的自动化固件构建项目。它以 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 为系统基础，通过 GitHub Actions 拉取指定上游源码、应用设备配置、调整 Linux 6.18 内核选项、集成常用软件包并生成适用于目标设备的 ITB sysupgrade 镜像。

本仓库保存的是构建工作流、设备配置和少量定制文件，并不是另一个独立维护的完整 OpenWrt 发行版。固件的系统主体仍来自 ImmortalWrt，上游源码提交会随每次构建记录。

> **当前开发分支：** `hopewrt-6.18`  
> **目标设备：** 京东云百里 RE-CP-03  
> **目标内核：** Linux 6.18  
> **代理方案定位：** 为 Honk 准备内核能力；Honk 本体不随当前固件预装，需在系统启动后独立安装。当前构建配置不包含 Nikki。

---

## 一、项目目标与特点

HopeWrt 不是简单地更换一个版本号或堆叠大量插件，而是围绕 RE-CP-03 的硬件和使用场景，整理一套可以重复执行、方便检查的构建流程。

- **专用设备目标：** 固定选择 MediaTek Filogic 平台下的 `jdcloud_re-cp-03`。
- **ImmortalWrt 上游基础：** 直接检出 ImmortalWrt 指定分支、标签或提交，不另行维护整套系统源码。
- **Linux 6.18 构建检查：** 编译前检查 MediaTek 平台内核版本，避免选错不含 6.18 的源码版本。
- **Honk 内核能力准备：** 对 BPF、Cgroup BPF、NETKIT 及相关网络过滤能力进行配置，并在构建后检查最终内核配置。
- **常用管理组件：** 集成 LuCI、Argon 主题及其配置组件。
- **远程访问组件：** 从 LinkEase 软件包仓库导入 DDNSTO 及 LuCI 管理界面。
- **构建结果可核对：** 输出固件、SHA256 校验、内核配置、构建配置差异和编译日志。

## 二、源码与上游项目

| 组成 | 上游来源 | 用途 |
| --- | --- | --- |
| 系统基础 | [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) | 系统主体、内核、驱动、目标平台和软件包构建体系 |
| LuCI Argon 主题 | [luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon) | Web 管理界面主题 |
| Argon 配置应用 | [luci-app-argon-config](https://github.com/jerrykuku/luci-app-argon-config) | Argon 主题的配置界面 |
| DDNSTO 核心包 | [nas-packages](https://github.com/linkease/nas-packages) | DDNSTO 相关程序包 |
| DDNSTO LuCI 界面 | [nas-packages-luci](https://github.com/linkease/nas-packages-luci) | DDNSTO 的 Web 管理界面 |
| Honk | [daeuniverse/honk](https://github.com/daeuniverse/honk) | 独立安装的网络代理程序；当前构建只准备相关内核能力，不直接编译或内置 Honk |

构建工作流默认使用 ImmortalWrt 提交 `b84931d5b1951dbbf320bb0f5d0c0e8dfbba4948`，并支持在手动触发时通过 `source_ref` 输入指定分支、标签或提交。工作流会在编译前检查所选源码的 MediaTek 平台是否配置 Linux 6.18。每次实际构建使用的准确源码提交，应以该次 Actions 日志和产物信息为准。

## 三、硬件适配与输出格式

| 项目 | 当前配置 |
| --- | --- |
| 路由器 | 京东云百里 RE-CP-03 |
| SoC | MediaTek MT7986A |
| 平台 | MediaTek Filogic |
| OpenWrt Target | `mediatek/filogic` |
| Device Profile | `jdcloud_re-cp-03` |
| 目标内核 | Linux 6.18 |
| 文件系统 / 镜像 | SquashFS sysupgrade ITB |
| 构建环境 | GitHub Actions / Ubuntu 22.04 |

工作流会校验 RE-CP-03 对应 DTS 文件的哈希，并检查上游设备镜像配方中的关键内核压缩设置，以降低设备目标或镜像配方意外变化带来的风险。

**注意：** MT7986A 是 SoC 型号，不是通用刷机型号。其他采用 MT7986A 的路由器，设备树、闪存布局、分区、引导程序和升级格式可能完全不同，不能因为芯片相同就刷入本项目镜像。

## 四、预集成软件与系统功能

以下内容以当前分支的 `config/hopewrt.seed` 和 `.github/workflows/build-hopewrt-618.yml` 为依据。

### 1. LuCI 管理界面

当前配置包含：

- `luci`、`luci-base`：LuCI Web 管理框架及基础组件。
- `luci-compat`：部分 LuCI 应用所需的兼容组件。
- `luci-i18n-base-zh-cn`：LuCI 基础简体中文语言包。
- `luci-i18n-firewall-zh-cn`：防火墙界面简体中文语言包。

### 2. Argon 主题

通过 Argon 上游 feed 引入：

- `luci-theme-argon`
- `luci-app-argon-config`

用于提供 Argon 管理界面主题和相应配置功能。

### 3. Honk：内核能力准备，不预装代理程序

这是本分支需要特别说明的部分：

**当前生成的固件不内置 Honk，也不内置 Nikki。** Honk 需要在刷入固件并启动系统后，按照 Honk 上游项目提供的安装方式单独安装和配置。

为了给 Honk 提供所需的内核基础，工作流会调整 Linux 6.18 的通用内核配置片段，重点涉及：

- BPF、BPF syscall、BPF JIT；
- Cgroups 与 Cgroup BPF；
- NETKIT；
- BPF 流量分类、动作和 ingress 调度相关能力；
- Netfilter / TProxy 相关能力。

构建结束前，工作流会检查实际生成的内核配置，确认关键选项存在且取值符合要求。**这些内核选项只是 Honk 运行所需能力的准备，不等于 Honk 已安装、已启动或已完成设备实测。**

Honk 上游项目：[daeuniverse/honk](https://github.com/daeuniverse/honk)

### 4. DDNSTO

当前工作流从 LinkEase 的两个仓库检索并复制对应软件包：

- `ddnsto`
- `luci-app-ddnsto`

如果上游仓库中找不到对应包或包结构不符合预期，工作流会报错停止，而不是静默跳过。

### 5. 常用工具与系统组件

当前配置还选择了：

| 软件包 | 用途 |
| --- | --- |
| `curl` | 命令行网络传输 |
| `ca-bundle` | CA 根证书 |
| `wget-ssl` | 支持 TLS 的下载工具 |
| `ip-full` | 完整版 ip 网络管理工具 |
| `ethtool` | 网卡链路和驱动信息查看 |
| `tcpdump` | 网络数据包分析 |
| `htop` | 进程与资源监控 |
| `nano` | 文本编辑 |
| `iperf3` | 网络吞吐测试 |
| `block-mount` | 块设备挂载支持 |
| `usbutils` | USB 设备信息查看 |
| `lsblk`、`fdisk` | 块设备与分区信息查看 |
| `kmod-tun` | TUN 设备内核模块 |

**当前配置没有选择 iStore，也没有选择 Nikki。** 如果后续分支或构建配置发生变化，应以实际工作流和 seed 文件为准，不应把其他分支的软件包清单套用到本分支。

## 五、适合哪些用户

**适合：**

- 使用京东云百里 RE-CP-03，愿意测试和维护定制固件的用户；
- 熟悉 ImmortalWrt / OpenWrt，能够查看日志并自行排查问题的进阶用户；
- 希望使用 Linux 6.18，并为后续独立安装 Honk 准备相关内核能力的用户；
- 需要 Argon 管理界面、DDNSTO 和常用诊断工具的用户；
- 愿意在刷机前核对设备、镜像和恢复方式的测试者。

**不适合：**

- 使用其他路由器型号、希望直接通刷的用户；
- 需要厂商官方售后或商业级稳定性承诺的生产环境；
- 希望代理程序开箱即用、无需自行安装和配置的用户；
- 不愿意核对镜像来源、设备目标和刷机风险的用户。

## 六、如何运行自动编译

1. 打开本仓库的 **Actions** 页面。
2. 选择 **Build HopeWrt 6.18 — RE-CP-03** 工作流。
3. 手动运行时填写 `source_ref`（默认值为工作流中指定的 ImmortalWrt 提交），并设置并行编译任务数 `jobs`（默认 2，允许范围 1–16）。
4. 启动构建并查看各步骤日志。
5. 成功或失败后，在本次运行的 Artifacts 中检查归档内容。

该工作流也配置为在向 `hopewrt-6.18` 分支推送提交时触发。推送触发时，未显式提供的输入使用工作流内的默认值。

### 构建产物

Artifact 名称格式：

`HopeWrt-RE-CP-03-<GitHub运行编号>`

工作流尝试归档：

- RE-CP-03 对应的 SquashFS sysupgrade ITB；
- `HOPEWRT-SHA256SUMS`：固件 SHA256 校验值；
- `HOPEWRT-MANIFEST.txt`：镜像与内核配置摘要；
- `kernel.config.txt`：实际构建出的内核配置；
- `diffconfig.txt`：本次固件配置差异；
- `build.log`：编译日志。

如果编译或后续检查失败，工作流仍会尝试上传已有诊断文件，便于定位问题。Artifact 的保留时间按工作流设置为 14 天。

## 七、6.18 内核适配检查

本分支不只要求源码版本号显示为 6.18，还会在构建流程中进行检查：

1. 检查 ImmortalWrt MediaTek 平台的 `KERNEL_PATCHVER` 是否为 6.18；
2. 检查 RE-CP-03 DTS 文件是否与预期版本一致；
3. 检查设备镜像配方中的关键设置；
4. 在通用 6.18 内核配置中启用 Honk 相关能力；
5. 编译后读取目标内核实际 `.config`；
6. 对 BPF、Cgroup BPF、NETKIT 等关键选项执行检查；
7. 生成 ITB 镜像并计算 SHA256。

这套检查能够尽早发现部分源码、配置和构建问题，但**编译成功不等于硬件适配已经完成**。真实设备仍需测试启动、以太网、无线网络、DHCP、LuCI、重启持久性，以及后续安装 Honk 后的实际运行情况。

## 八、刷机前须知

1. 确认设备为京东云百里 RE-CP-03。
2. 确认下载的是本分支生成的 sysupgrade ITB，而不是其他设备或其他用途的镜像。
3. 核对 SHA256，确保文件完整。
4. 提前备份配置和重要数据，并确认自己了解设备的恢复途径。
5. 不要把编译成功当作真实设备启动成功的证明。
6. 首次测试新内核时，建议先准备好有线连接和可靠的恢复方案。
7. Honk 不在当前固件内置；刷机后需独立安装，且应选择与当前系统架构、内核和依赖匹配的版本。

## 九、项目边界与免责声明

- HopeWrt 是基于上游项目构建的个人 / 社区性质适配项目，不代表京东云、ImmortalWrt 或第三方软件作者。
- ImmortalWrt、Argon、DDNSTO、Honk 等项目各自的代码、商标和许可证归其上游维护者所有。
- 本项目不提供代理节点、订阅、账号或远程访问服务。
- 本项目不承诺所有构建产物均已在真实设备上完成长期稳定性测试。
- 使用者应自行判断设备兼容性并承担刷机、配置变更和数据丢失等风险。

## 十、上游项目与致谢

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
- [Argon Theme](https://github.com/jerrykuku/luci-theme-argon)
- [Argon Config](https://github.com/jerrykuku/luci-app-argon-config)
- [LinkEase nas-packages](https://github.com/linkease/nas-packages)
- [LinkEase nas-packages-luci](https://github.com/linkease/nas-packages-luci)
- [Honk](https://github.com/daeuniverse/honk)

感谢以上项目及其维护者提供的开源系统、软件包和相关技术成果。

---

<p align="center">
  <sub>HopeWrt 6.18 · JDCloud RE-CP-03 · ImmortalWrt Build Project</sub>
</p>
