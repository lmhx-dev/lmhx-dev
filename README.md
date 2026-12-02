<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:39d353&height=160&section=header&text=lmhx-dev&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Android%20ROM%20%2F%20Reverse%20Engineering%20%2F%20Kernel&descSize=16&descAlignY=58" width="100%"/>

**蓝梦涵星** · Android ROM 移植 / 逆向分析 / 内核

<sub>Porting ROMs, reversing binaries, and occasionally fixing what the OEM left broken.</sub>

<br/>

<a href="https://github.com/lmhx-dev"><img src="https://img.shields.io/github/followers/lmhx-dev?style=flat-square&logo=github&label=Followers&color=1f6feb" alt="Followers"/></a>
<img src="https://komarev.com/ghpvc/?username=lmhx-dev&style=flat-square&color=1f6feb&label=Profile+Views" alt="Profile Views"/>

</div>

---

## About / 关于

<table>
<tr><td width="50%" valign="top">

**中文**

把不同厂商的 Android 系统、HAL 和内核搬到别的机型上跑，
顺带把跑不起来的部分拆开看清楚。

- 🧩 **ROM 移植** — Flyme / ColorOS / HyperOS / LineageOS 跨机型适配
- 🔬 **逆向分析** — smali、native ELF、SELinux 策略、闭源 HAL
- ⚙️ **内核与 Recovery** — 设备树、TWRP / OrangeFox、调度器
- 🖥️ **系统工具** — Windows 端构建与定制工具链

</td><td width="50%" valign="top">

**English**

Bringing another vendor's Android system, HALs and kernel onto a
device they were never meant to run on — then figuring out why
the parts that break, break.

- 🧩 **ROM Porting** — Flyme / ColorOS / HyperOS / LineageOS across devices
- 🔬 **Reverse Engineering** — smali, native ELF, SELinux policy, closed-source HALs
- ⚙️ **Kernel & Recovery** — device trees, TWRP / OrangeFox, schedulers
- 🖥️ **System Tooling** — Windows build & customization toolchain

</td></tr>
</table>

---

## Featured / 精选项目

<table>
<tr>
<td width="50%" valign="top">

### 🪟 WindowsTerminal-CN
<a href="https://github.com/lmhx-dev/WindowsTerminal-CN"><img src="https://img.shields.io/github/stars/lmhx-dev/WindowsTerminal-CN?style=flat-square&logo=github&color=e3b341" alt="stars"/></a>
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"/>
<img src="https://img.shields.io/badge/MIT-green?style=flat-square" alt="MIT"/>

基于 `microsoft/terminal` **v1.12** 的定制构建，完整中文化，
并修复 Windows 10 便携版（无 AppX 身份）下拖放失效的问题
—— 改走原生 `WM_DROPFILES`，绕开在非打包进程中失效的 WinRT DataView。

</td>
<td width="50%" valign="top">

### 📱 twrp_device_oplus_sm88xx
<a href="https://github.com/lmhx-dev/twrp_device_oplus_sm88xx"><img src="https://img.shields.io/github/stars/lmhx-dev/twrp_device_oplus_sm88xx?style=flat-square&logo=github&color=e3b341" alt="stars"/></a>
<img src="https://img.shields.io/badge/TWRP-16.0-orange?style=flat-square" alt="TWRP"/>
<img src="https://img.shields.io/badge/SM8850-canoe-blue?style=flat-square" alt="SM8850"/>

高通 **SM8850**（`canoe`）欧加系设备的 TWRP 设备树。
ADB / Display / Decryption / Fastbootd / MTP / Sideload 全通，
新增机型只需在 `kModelInfoMap` 里追加一条 `prjname`。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧭 android_manifests
<a href="https://github.com/lmhx-dev/android_manifests"><img src="https://img.shields.io/github/stars/lmhx-dev/android_manifests?style=flat-square&logo=github&color=e3b341" alt="stars"/></a>
<img src="https://img.shields.io/badge/LineageOS-24.0-167c80?style=flat-square" alt="LOS"/>
<img src="https://img.shields.io/badge/Realme%20GT8%20Pro-lafa-blue?style=flat-square" alt="lafa"/>

Realme GT 8 Pro（`lafa`）的本地 manifest，
一条 `repo init` + `local_manifests` 就能同步出可编译的 LineageOS 24.0 源码树。

</td>
<td width="50%" valign="top">

### 🔧 android_device_realme_lafa
<a href="https://github.com/lmhx-dev/android_device_realme_lafa"><img src="https://img.shields.io/badge/Makefile-427819?style=flat-square" alt="Makefile"/>
<img src="https://img.shields.io/badge/LineageOS-24.0-167c80?style=flat-square" alt="LOS"/></a>

`lafa` 的设备树：overlay、VINTF、`proprietary-files.txt`、
`extract-files.py` 与 `setup-makefiles.py` 一应俱全，
可直接从原厂包提取闭源 blob。

</td>
</tr>
</table>

<details>
<summary><b>全部仓库 / All repositories</b></summary>

<br/>

**原创 / Original**

| 仓库 | 说明 |
|---|---|
| [WindowsTerminal-CN](https://github.com/lmhx-dev/WindowsTerminal-CN) | Windows Terminal 1.12 中文定制版（拖放修复 + 全汉化） |
| [twrp_device_oplus_sm88xx](https://github.com/lmhx-dev/twrp_device_oplus_sm88xx) | SM8850 / canoe 的 TWRP 设备树 |
| [twrp_device_oplus_sm87xx](https://github.com/lmhx-dev/twrp_device_oplus_sm87xx) | SM87xx / sun 的 TWRP 设备树 |
| [android_device_realme_lafa](https://github.com/lmhx-dev/android_device_realme_lafa) | Realme GT8 Pro (lafa) LineageOS 设备树 |
| [android_hardware_oplus](https://github.com/lmhx-dev/android_hardware_oplus) | OPPO/OnePlus 硬件抽象层（LineageOS 分支） |
| [android_manifests](https://github.com/lmhx-dev/android_manifests) | lafa 的 LineageOS 24.0 本地 manifest |
| [kernel_manifest](https://github.com/lmhx-dev/kernel_manifest) | 内核编译 manifest 与构建入口 |

**上游同步 / Mirrors & Forks**

OPPO / OnePlus / Realme SM8750 · SM8850 的设备树、内核、vendor blob，
以及 `skyward`、`homeproxy`、`3x-ui-cn`、`iStoreOS-Actions` 等工具镜像。

</details>

---

## Tech Stack / 技术栈

<div align="center">

**ROM & Android**

<img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
<img src="https://img.shields.io/badge/LineageOS-167C80?style=for-the-badge&logo=lineageos&logoColor=white" alt="LineageOS"/>
<img src="https://img.shields.io/badge/AOSP-34A853?style=for-the-badge&logo=android&logoColor=white" alt="AOSP"/>
<img src="https://img.shields.io/badge/Magisk-00AF9C?style=for-the-badge&logo=magisk&logoColor=white" alt="Magisk"/>
<img src="https://img.shields.io/badge/KernelSU-1976D2?style=for-the-badge&logo=linux&logoColor=white" alt="KernelSU"/>

**Languages**

<img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C"/>
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"/>
<img src="https://img.shields.io/badge/Shell-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Shell"/>
<img src="https://img.shields.io/badge/Makefile-427819?style=for-the-badge&logo=gnu&logoColor=white" alt="Makefile"/>

**Toolchain**

<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>
<img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"/>
<img src="https://img.shields.io/badge/Ghidra-FF6B35?style=for-the-badge&logo=ghidra&logoColor=white" alt="Ghidra"/>
<img src="https://img.shields.io/badge/IDA%20Pro-8B0000?style=for-the-badge&logo=ida&logoColor=white" alt="IDA Pro"/>

</div>

---

## Activity / 活跃度

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=lmhx-dev&theme=github_dark" alt="Profile Summary" width="100%"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=lmhx-dev&theme=github_dark" alt="Top Languages by Commit" height="170"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=lmhx-dev&theme=github_dark" alt="Repos per Language" height="170"/>

</div>

---

<div align="center">

<sub>本站所有设备树与工具均为个人爱好产物，刷机有风险，后果自负。<br/>
All device trees and tools here are hobby work — flash at your own risk.</sub>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:39d353&height=90&section=footer" width="100%"/>

</div>
<!-- verify 1796186468 -->
