# DSH-Go Huawei DroiTong Patch Build

![Release](https://img.shields.io/badge/Release-v.2-1B7A6F)
![Upstream](https://img.shields.io/badge/Upstream-DSH%20Go%20v1.0.16-2C6E9B)
![Platform](https://img.shields.io/badge/Platform-HarmonyOS%20%C2%B7%20DroiTong-7A4E6B)
![Build](https://img.shields.io/badge/Build-Unofficial%20patch-D49A2A)
![Engine](https://img.shields.io/badge/Engine%20startup-Fixed-C8553D)

**An unofficial patched build of DSH Go v1.0.16 for HarmonyOS + DroiTong, fixing local-engine startup failures in the container environment.**

This build targets the **HarmonyOS + DroiTong** container environment and fixes three local-engine startup issues so the engine can initialize and start correctly. It is an unofficial build with no affiliation to the upstream DSH Go project. For other systems or runtime environments, use the official release.

> **Compatibility note.** According to user feedback, this patched build is intended for HarmonyOS 7; HarmonyOS 6 and earlier may have issues. Back up your data and configuration before upgrading or replacing files.

---

## 1. What this fixes

When DSH Go runs on HarmonyOS devices inside the DroiTong container, the local engine may fail to start because of container-environment differences. This build addresses three startup problems:

| Issue | Symptom | Status |
|---|---|---|
| **PRoot initialization failure** | PRoot cannot initialize inside the container, so the local engine fails to start | Fixed |
| **`getcwd` anomaly** | Reading the current working directory fails abnormally in the container | Fixed |
| **`clone3` thread creation error** | Thread creation fails with an error in the container | Fixed |

---

## 2. Supported environment

| Item | Description |
|---|---|
| Operating system | HarmonyOS (community feedback: HarmonyOS 7; earlier versions may have issues) |
| Container | DroiTong |
| Upstream version | DSH Go v1.0.16 |
| Build type | Unofficial patch build |
| Release | v.2 |
| Download | [Releases · v.2](https://github.com/QQZping/dsh-go-huawei-droitong/releases/tag/v.2) |

---

## 3. Download

Build packages are published under the **v.2** tag on GitHub Releases:

**[Download the latest build from Releases](https://github.com/QQZping/dsh-go-huawei-droitong/releases/tag/v.2)**

- Download the matching package from the Release page and check the version and notes shown there.
- Back up existing data and configuration before upgrading or replacing files.
- If you encounter a problem, see the FAQ below and report it via Issues.

---

## 4. FAQ

**Is this an official release?**  
No. This is an unofficial patched build based on upstream DSH Go v1.0.16. It only fixes local-engine startup issues under the HarmonyOS + DroiTong container environment and is not affiliated with the upstream project.

**What has been fixed?**  
Three local-engine startup issues under HarmonyOS + DroiTong: PRoot initialization failure, abnormal `getcwd` behavior, and `clone3` thread creation errors.

**Which environments are supported?**  
This build targets the HarmonyOS + DroiTong container environment only. Other systems and runtime environments are outside the scope of these fixes; use the official release there.

**How do I report an issue?**  
Open an issue in this repository with your device model, HarmonyOS version, DroiTong version, the DSH Go version you are using, and relevant logs or screenshots.

---

## 5. Notes and disclaimer

- This is an **unofficial patched build** based on upstream DSH Go v1.0.16 and is not affiliated with the upstream project.
- Fixes are limited to the local-engine startup issues listed above and are not guaranteed to work on other environments or later upstream versions.
- Back up your data and configuration before upgrading, replacing, or modifying files.
- This project is provided **as is**, without any express or implied warranty.

---

DSH-Go Huawei DroiTong Patch Build · Unofficial build based on upstream DSH Go v1.0.16
