# HopeWrt 6.18｜京东云百里 RE-CP-03

<p align="center">
  <strong>基于 ImmortalWrt 主线的 MT7986A 专用固件构建项目</strong><br>
  面向 JDCloud 百里 RE-CP-03，输出 SquashFS sysupgrade ITB
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Target-RE--CP--03-blue?style=flat-square" alt="RE-CP-03">
  <img src="https://img.shields.io/badge/Kernel-Linux%206.18-orange?style=flat-square" alt="Linux 6.18">
  <img src="https://img.shields.io/badge/Theme-Carbon-black?style=flat-square" alt="Carbon">
  <img src="https://img.shields.io/badge/Build-GitHub%20Actions-green?style=flat-square" alt="GitHub Actions">
</p>

HopeWrt 是一个面向京东云百里 RE-CP-03（MediaTek MT7986A）的定制构建项目。仓库保存构建工作流、设备配置和首次启动默认设置；系统主体、内核及设备支持来自 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)。

> **当前分支：** `hopewrt-6.18`  
> **系统底座：** ImmortalWrt 主线（构建时锁定并记录实际提交）  
> **目标内核：** Linux 6.18.x  
> **目标设备：** JDCloud RE-CP-03 / MT7986A  
> **镜像格式：** SquashFS sysupgrade ITB  
> **默认管理地址：** `192.168.2.1`

## 项目目标

- 以 ImmortalWrt 主线为基础，选择其 MediaTek Filogic 目标下的 Linux 6.18 内核配置。
- 保留 RE-CP-03 对应的设备树和上游 ITB 镜像配方，不将其他 MT7986A 设备配置混用。
- 内置 Honk 及其 LuCI 管理界面，并准备 BTF、eBPF、Cgroup BPF、NETKIT 等相关内核能力。
- 内置 DDNSTO 核心程序和 LuCI 管理界面。
- 内置 Carbon LuCI 主题，并设为默认主题。
- 设置 LAN 地址为 `192.168.2.1/24`，默认 LuCI 语言为简体中文。
- 不集成 Argon，不集成 Nikki。
- 对关键配置和构建产物执行检查，保存校验值与诊断信息。

## 集成组件

| 组件 | 来源 / 包名 | 说明 |
| --- | --- | --- |
| 系统底座 | [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) | 主线源码；构建前检查 MediaTek 的 `KERNEL_PATCHVER` 为 6.18 |
| Web 管理 | LuCI | LuCI 基础框架及简体中文语言包 |
| Carbon 主题 | [luci-theme-carbon](https://github.com/mrjoechen/luci-theme-carbon) | 内置并设为默认主题 |
| Honk | [daeuniverse/honk](https://github.com/daeuniverse/honk) | 使用上游 `v0.1.0-beta.8` 源码构建 |
| Honk 管理界面 | `luci-app-honk` | LuCI 管理页面 |
| BTF 支持 | `vmlinux-btf-builtin` | 为依赖 BTF 的功能提供内核信息 |
| DDNSTO | [nas-packages](https://github.com/linkease/nas-packages) | DDNSTO 核心程序 |
| DDNSTO 管理界面 | [nas-packages-luci](https://github.com/linkease/nas-packages-luci) | LuCI 管理页面 |

Honk 上游发布版本可能随时间变化。本分支当前以 `v0.1.0-beta.8` 为构建版本，不把未发布的开发提交标记成正式发行版。Honk 的构建需要 Rust 工具链和 eBPF linker；工作流从 Honk 源码中的工具链文件及版本锁定文件读取对应版本，并在构建后检查 Honk 软件包是否生成。

## 设备与内核配置

| 项目 | 配置 |
| --- | --- |
| 设备 | JDCloud 百里 RE-CP-03 |
| SoC | MediaTek MT7986A |
| Target | `mediatek/filogic` |
| Device Profile | `jdcloud_re-cp-03` |
| Linux | 6.18.x |
| 文件系统 | SquashFS |
| 升级镜像 | sysupgrade ITB |
| 默认 LAN | `192.168.2.1/24` |

工作流会校验 RE-CP-03 DTS 文件的预期哈希，并检查上游设备镜像配方中的关键设置。Honk 所需内核能力会在通用 6.18 配置片段中设置，并在编译后检查最终生成的内核 `.config`，包括：

- BPF、BPF syscall、BPF JIT；
- Debug Info、DWARF5、BTF；
- Cgroups、Cgroup BPF；
- NETKIT；
- BPF traffic classifier/action、ingress 调度能力；
- Netfilter / TProxy 相关选项。

这些配置检查可以发现一部分构建问题，但不能替代真实设备验证。**编译成功不代表固件已经在 RE-CP-03 上验证启动或长期稳定运行。**

## 默认设置

首次启动默认脚本位于 `files/etc/uci-defaults/99-hopewrt`，设置：

- LAN IP：`192.168.2.1`
- LAN 子网掩码：`255.255.255.0`
- LuCI 语言：`zh_cn`
- LuCI 主题路径：`/luci-static/carbon`

若设备原有管理地址与此不同，刷机后请将电脑网络设置调整到 `192.168.2.0/24` 网段，再访问 `http://192.168.2.1`。

## 自动编译

工作流文件：`.github/workflows/build-hopewrt-618.yml`

可通过 GitHub 仓库的 **Actions** 页面手动运行 **Build HopeWrt 6.18 — RE-CP-03**。手动运行参数：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `source_ref` | `b84931d5b1951dbbf320bb0f5d0c0e8dfbba4948` | ImmortalWrt 主线提交；可填写分支、标签或提交 SHA，但必须满足 MediaTek 6.18 检查 |
| `jobs` | `2` | 并行任务数，允许 1–16 |

向 `hopewrt-6.18` 分支推送提交也会触发构建。工作流配置了同一分支构建并发控制，新构建会取消同组中较旧的运行任务。

### 构建产物

成功构建后，Actions Artifact 名称格式为：

`HopeWrt-RE-CP-03-<运行编号>`

归档内容包括：

- RE-CP-03 SquashFS sysupgrade ITB；
- `HOPEWRT-SHA256SUMS`：固件 SHA256；
- `HOPEWRT-MANIFEST.txt`：构建版本和内核配置摘要；
- `kernel.config.txt`：最终内核配置；
- `diffconfig.txt`：配置差异；
- `build.log`：编译日志；
- 生成的软件包 APK（若存在）。

即使构建失败，工作流也会尝试上传已有诊断文件。Artifact 当前保留 14 天。

## 刷机前须知

1. 确认设备型号为京东云百里 RE-CP-03；不要仅凭 MT7986A 芯片型号判断兼容。
2. 确认镜像来自本仓库对应的 Actions 构建产物。
3. 下载后先核对 SHA256。
4. 提前备份配置和重要数据，并准备可靠的恢复方式。
5. 首次测试 6.18 内核时，建议保留有线连接和可用的救援环境。
6. 编译成功不等于真实硬件测试通过；首次启动后应逐项检查有线网络、无线网络、DHCP、LuCI、重启持久性及 Honk 运行情况。

## 项目边界

- 本项目是个人定制构建，不代表京东云、ImmortalWrt 或任何第三方项目。
- Honk、Carbon、DDNSTO 及其依赖分别由上游项目维护，版权和许可归各自作者所有。
- 本项目不提供代理节点、订阅、账号或远程访问服务。
- 不承诺所有构建产物均已完成真实设备的长期稳定性测试。
- 使用者应自行核对设备型号、镜像来源及恢复方案，并承担刷机风险。

## 上游项目

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
- [Honk](https://github.com/daeuniverse/honk)
- [daeuniverse OpenWrt packages](https://github.com/daeuniverse/openwrt-packages)
- [Carbon LuCI theme](https://github.com/mrjoechen/luci-theme-carbon)
- [LinkEase nas-packages](https://github.com/linkease/nas-packages)
- [LinkEase nas-packages-luci](https://github.com/linkease/nas-packages-luci)

---

<p align="center"><sub>HopeWrt 6.18 · JDCloud RE-CP-03 · ImmortalWrt Build Project</sub></p>
