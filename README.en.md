<div align="center">
  <img src="docs/assets/banner-en.svg" alt="DSH-Go Huawei DroiTong Patch Build" width="100%">
  <br><br>
  <a href="README.md"><img src="https://img.shields.io/badge/Language-简体中文-e11d48?style=for-the-badge" alt="简体中文"></a>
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
  <a href="#overview">Overview</a> · <a href="#whats-fixed">What's Fixed</a> · <a href="#environment">Environment</a> · <a href="#download">Download</a> · <a href="#faq">FAQ</a>
</div>

<br>

**DSH-Go Huawei DroiTong Patch Build** is an unofficial patched build based on upstream **DSH Go v1.0.16**. It targets the **HarmonyOS + DroiTong** container environment and fixes local engine startup failures in that environment.

> This is an unofficial build and is not affiliated with the upstream DSH Go project. For other systems or runtime environments, please use the official release.

---

## Overview

When DSH Go runs on HarmonyOS devices inside the DroiTong container, the local engine may fail to start because of container environment differences. This build addresses the following three startup issues so that the engine can initialize and start properly under HarmonyOS + DroiTong.

<table>
<tr>
<td width="33%" valign="top">
<b>PRoot Initialization</b><br><br>
<sub>Fixes PRoot initialization failure inside the container that prevented the local engine from starting.</sub>
</td>
<td width="33%" valign="top">
<b>getcwd Handling</b><br><br>
<sub>Fixes abnormal <code>getcwd</code> behavior in the container so the engine no longer aborts startup on working-directory resolution.</sub>
</td>
<td width="33%" valign="top">
<b>clone3 Thread Creation</b><br><br>
<sub>Fixes <code>clone3</code> thread creation errors in the container so the engine can create the threads it requires.</sub>
</td>
</tr>
</table>

## What's Fixed

| Issue | Symptom | Status |
| --- | --- | --- |
| **PRoot initialization failure** | PRoot cannot initialize inside the container and the local engine fails to start | Fixed |
| **`getcwd` anomaly** | Obtaining the current working directory fails abnormally in the container | Fixed |
| **`clone3` thread creation error** | Thread creation fails with an error in the container | Fixed |

## Environment

| Item | Description |
| --- | --- |
| Operating system | HarmonyOS |
| Container | DroiTong (卓易通) |
| Upstream version | DSH Go v1.0.16 |
| Build type | Unofficial Patch Build |
| Release | v.2 |
| Download | [Releases · v.2](https://github.com/QQZping/dsh-go-huawei-droitong/releases/tag/v.2) |

## Download

Build artifacts are published under the **v.2** tag on the GitHub Releases page:

**[Get the latest build from Releases](https://github.com/QQZping/dsh-go-huawei-droitong/releases/tag/v.2)**

- Download the corresponding artifact from the Release page above and check the version and notes listed there;
- Back up your existing data and configuration before upgrading or replacing files;
- If you encounter any issue, see the FAQ below and report it via Issues.

## FAQ

<details>
<summary><b>Is this an official release?</b></summary>
<br>
No. This is an unofficial patched build based on upstream DSH Go v1.0.16. It only provides fixes for local engine startup issues under the HarmonyOS + DroiTong container environment and is not affiliated with the upstream project.
</details>

<details>
<summary><b>What has been fixed?</b></summary>
<br>
Three local engine startup issues under HarmonyOS + DroiTong are fixed: PRoot initialization failure, abnormal <code>getcwd</code> behavior, and <code>clone3</code> thread creation errors.
</details>

<details>
<summary><b>Which environments are supported?</b></summary>
<br>
This build targets the HarmonyOS + DroiTong container environment only. Other systems or runtime environments are outside the scope of these fixes; please use the official release there.
</details>

<details>
<summary><b>How do I report an issue?</b></summary>
<br>
Please open an issue in this repository with your device model, HarmonyOS version, DroiTong version, the DSH Go version you are using, and relevant logs or screenshots so the problem can be located.
</details>

## Notes and Disclaimer

- This is an **unofficial patched build** based on upstream DSH Go v1.0.16 and is not affiliated with the upstream project;
- Fixes are limited to the local engine startup issues listed above and are not guaranteed to work on other environments or later upstream versions;
- Back up your data and configuration before upgrading, replacing or modifying files;
- This project is provided "as is", without any express or implied warranty.

<div align="center">
<br>
<sub>DSH-Go Huawei DroiTong Patch Build · Unofficial build based on upstream DSH Go v1.0.16</sub>
</div>
