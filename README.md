<div align="center">
  <img src="docs/assets/banner-zh.svg" alt="DSH-Go Huawei DroiTong Patch Build" width="100%">
  <br><br>
  <a href="README.en.md"><img src="https://img.shields.io/badge/Language-English-2563eb?style=for-the-badge" alt="English"></a>
  <img src="https://img.shields.io/badge/Release-v.2-16a34a?style=for-the-badge&logo=github&logoColor=white" alt="Release v.2">
  <img src="https://img.shields.io/badge/Upstream-DSH%20Go%20v1.0.16-0ea5e9?style=for-the-badge" alt="Upstream v1.0.16">
  <img src="https://img.shields.io/badge/Platform-HarmonyOS%20%C2%B7%20DroiTong-7c3aed?style=for-the-badge" alt="HarmonyOS · DroiTong">
  <img src="https://img.shields.io/badge/Build-Unofficial%20Patch-f59e0b?style=for-the-badge" alt="Unofficial Patch">
  <img src="https://img.shields.io/badge/Engine%20Startup-Fixed-34d399?style=for-the-badge" alt="Engine Startup Fixed">
  <br><br>
  <a href="https://github.com/QQZping/dsh-go-huawei-droitong/releases/tag/v.2">
    <img src="https://img.shields.io/badge/Download-v.2%20Release-16a34a?style=for-the-badge&logo=github&logoColor=white" alt="Download v.2 Release">
  </a>
  <br><br>
  <a href="#项目简介">项目简介</a> · <a href="#修复内容">修复内容</a> · <a href="#适用环境">适用环境</a> · <a href="#下载">下载</a> · <a href="#常见问题">常见问题</a>
</div>

<br>

**DSH-Go Huawei DroiTong Patch Build** 是基于上游 **DSH Go v1.0.16** 的非官方修复构建版本，面向 **HarmonyOS + 卓易通（DroiTong）** 容器环境，修复本机引擎在该环境下的启动失败问题。

> 本项目为非官方构建，与上游 DSH Go 官方无隶属关系。如你在其他系统或运行环境中使用，请以官方发布版本为准。

---

## 项目简介

在 HarmonyOS 设备上通过卓易通（DroiTong）容器运行 DSH Go 时，本机引擎可能因容器环境差异而无法正常启动。本构建针对以下三类启动问题进行了修复，使引擎能够在 HarmonyOS + 卓易通环境中完成初始化并正常启动。

<table>
<tr>
<td width="33%" valign="top">
<b>PRoot 初始化修复</b><br><br>
<sub>解决容器环境下 PRoot 初始化启动失败、导致本机引擎无法拉起的问题。</sub>
</td>
<td width="33%" valign="top">
<b>getcwd 异常修复</b><br><br>
<sub>修复容器环境下 <code>getcwd</code> 路径获取异常，避免引擎因工作目录解析失败而中断启动。</sub>
</td>
<td width="33%" valign="top">
<b>clone3 线程创建修复</b><br><br>
<sub>修复容器环境下 <code>clone3</code> 线程创建报错，保证引擎运行所需线程能够正常创建。</sub>
</td>
</tr>
</table>

## 修复内容

| 问题 | 表现 | 状态 |
| --- | --- | --- |
| **PRoot 初始化启动失败** | 容器内 PRoot 无法完成初始化，本机引擎启动失败 | 已修复 |
| **`getcwd` 路径获取异常** | 容器环境下获取当前工作目录异常 | 已修复 |
| **`clone3` 线程创建报错** | 容器环境下创建线程失败并报错 | 已修复 |

## 适用环境

| 项目 | 说明 |
| --- | --- |
| 运行系统 | HarmonyOS |
| 运行容器 | 卓易通（DroiTong） |
| 上游版本 | DSH Go v1.0.16 |
| 构建类型 | 非官方修复构建（Unofficial Patch Build） |
| 发布版本 | v.2 |
| 下载地址 | [Releases · v.2](https://github.com/QQZping/dsh-go-huawei-droitong/releases/tag/v.2) |

## 下载

构建包发布于 GitHub Releases 页面的 **v.2** 标签：

**[前往 Releases 下载最新构建包](https://github.com/QQZping/dsh-go-huawei-droitong/releases/tag/v.2)**

- 请从上述 Release 页面获取对应构建包，并核对页面中的版本与说明；
- 升级或替换前建议先备份现有数据与配置；
- 如遇问题，请参考下方“常见问题”并在 Issues 中反馈。

## 常见问题

<details>
<summary><b>这是官方版本吗？</b></summary>
<br>
不是。本项目是基于上游 DSH Go v1.0.16 的非官方修复构建，仅针对 HarmonyOS + 卓易通（DroiTong）容器环境的本机引擎启动问题提供修复，与上游官方无隶属关系。
</details>

<details>
<summary><b>修复了哪些问题？</b></summary>
<br>
修复了本机引擎在 HarmonyOS + 卓易通容器环境下的三类启动问题：PRoot 初始化启动失败、<code>getcwd</code> 路径获取异常、<code>clone3</code> 线程创建报错。
</details>

<details>
<summary><b>适用于哪些环境？</b></summary>
<br>
本构建仅面向 HarmonyOS + 卓易通（DroiTong）容器环境；其他系统或运行环境不在本构建的修复范围内，建议使用官方版本。
</details>

<details>
<summary><b>如何反馈问题？</b></summary>
<br>
请在仓库 Issues 中说明设备型号、HarmonyOS 版本、卓易通版本、所使用的 DSH Go 版本，并附上相关日志或截图，以便定位问题。
</details>

## 说明与免责声明

- 本项目为**非官方修复构建**，基于上游 DSH Go v1.0.16，与上游官方无隶属关系；
- 修复范围限于上述本机引擎启动问题，不保证对其他环境或后续上游版本适用；
- 升级、替换或修改前请自行备份数据与配置；
- 本项目按现状提供，不对使用后果作任何明示或暗示的担保。

<div align="center">
<br>
<sub>DSH-Go Huawei DroiTong Patch Build · Unofficial build based on upstream DSH Go v1.0.16</sub>
</div>
