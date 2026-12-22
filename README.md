<div align="center">

# 👋 你好，我是 rewio990 / Hi, I'm rewio990

### 📱 iOS 应用构建 · 校园工具 · AIGC 视频创作
### iOS App Builds · Campus Tools · AIGC Video Creation

![iOS](https://img.shields.io/badge/iOS-26.0%2B-black?logo=apple&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-SwiftUI-orange?logo=swift&logoColor=white)
![Android](https://img.shields.io/badge/Android-Kotlin-green?logo=android&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-blue?logo=githubactions&logoColor=white)
![China](https://img.shields.io/badge/🇨🇳-China-red)

</div>

---

## 🧑‍💻 关于我 / About Me

- 📱 专注 iOS 未签 IPA 云端构建：GitHub Actions macOS Runner 编译、验包后交付
  Focused on cloud-built unsigned iOS IPAs: compiled on GitHub Actions macOS runners, verified before delivery
- 🏫 做校园实用工具：一码收藏、工贸助手、流媒体与定位类应用
  Building practical campus tools: one-code collection, campus assistant, streaming and location apps
- 🎬 AIGC 视频创作：60 秒短片、旁白加烧录字幕、光影风格
  AIGC video creation: 60-second shorts with narration, burned-in subtitles, and light-and-shadow styling
- ⚙️ 验收只认实测：包名、版本、最低系统、签名状态逐项核过才算出包
  Verification over claims: bundle ID, version, minimum OS, and signing state are checked item by item

---

## 🚀 项目 / Projects

| 项目 Project | 说明 Description | 平台 Platform |
|---|---|---|
| 🎬 [ziap-dreamby-build](https://github.com/rewio990/ziap-dreamby-build) | Ziap / Wine 影视搜索聚合应用，iOS 未签 IPA + Android Debug APK 双平台云端构建<br>Ziap / Wine media search aggregator, dual-platform cloud builds for unsigned iOS IPA and Android debug APK | iOS 18+ / Android |
| 🏫 [campusone-ipa-build](https://github.com/rewio990/campusone-ipa-build) | 工贸助手 CampusOne，校园生活一站式工具<br>CampusOne, an all-in-one campus life assistant | iOS 15+ |
| 🎵 [folia-ipa-build](https://github.com/rewio990/folia-ipa-build) | Folia 音乐流媒体客户端构建<br>Folia music streaming client build | iOS |
| 📍 [reloc-ipa-build](https://github.com/rewio990/reloc-ipa-build) | Reloc 定位类工具构建<br>Reloc location utility build | iOS |
| 🌐 [singproxy-ipa-build](https://github.com/rewio990/singproxy-ipa-build) | SingProxy sing-box 客户端构建<br>SingProxy sing-box client build | iOS |
| 📺 [streamstudio-ipa-build](https://github.com/rewio990/streamstudio-ipa-build) | StreamStudio 流媒体工作室构建<br>StreamStudio streaming studio build | iOS |

---

## 🔨 构建流程 / Build Pipeline

```text
源码 ZIP / Source ZIP
        │
        ▼
GitHub Actions · macOS Runner
        │
        ▼
xcodebuild 未签编译 / Unsigned build (CODE_SIGNING_ALLOWED=NO)
        │
        ▼
验包 / Verify: Bundle ID · Version · Minimum OS · Entitlements
        │
        ▼
Release 发布 IPA / IPA published to Releases
```

> ⚠️ 所有 IPA 均为未签名包，需使用自有证书签名后安装。
> All IPAs are unsigned and must be signed with your own certificate before installation.

---

## 🛠️ 技术栈 / Tech Stack

<div align="center">

![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0071E3?style=for-the-badge&logo=swift&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Xcode](https://img.shields.io/badge/Xcode-147EFB?style=for-the-badge&logo=xcode&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## 📌 说明 / Notes

- 本账号仓库主要用于个人应用的云端构建与发布，源码归原作者所有。
  Repositories here are mainly for personal cloud builds and releases; source code belongs to its original authors.
- 构建失败会当轮修复重跑，出包验完第一时间发布。
  Failed builds are fixed and rerun in the same round; verified packages are published immediately.

<div align="center">

### ⭐ 欢迎 Star / Stars are welcome ⭐

</div>

---

## 🌟 核心能力 / Core Capabilities

| 能力 Capability | 详情 Details |
|---|---|
| 📦 云端构建 Cloud Builds | GitHub Actions macOS Runner 全自动编译，源码 ZIP 上传即触发<br>Fully automated builds on GitHub Actions macOS runners, triggered by source ZIP upload |
| 🔍 验包 Verify | Bundle ID、版本号、最低系统、权限说明、App Group 逐项核对<br>Bundle ID, version, minimum OS, usage descriptions, and App Groups checked item by item |
| 🛡️ 签名提示 Signing Notes | 每个包附签名注意事项，扩展与 App Group 不丢<br>Signing notes with every package, extensions and App Groups preserved |
| 🔁 失败自修 Self-Healing | 编译错误当轮定位修复重跑，不让失败过夜<br>Compile errors located, fixed, and rerun in the same round |
| 🎬 AIGC 创作 AIGC Creation | 文生视频、AI 旁白、烧录字幕、超分辨率放大<br>Text-to-video, AI narration, burned-in subtitles, super-resolution upscaling |
| 🌐 网络工程 Networking | 服务器运维、线路实测、BGP 上游分析<br>Server operations, route measurement, BGP upstream analysis |

## 📊 GitHub 数据 / GitHub Stats

<div align="center">

![Stats](https://github-readme-stats.vercel.app/api?username=rewio990&show_icons=true&theme=tokyonight&hide_border=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=rewio990&layout=compact&theme=tokyonight&hide_border=true)

![Streak](https://github-readme-streak-stats.herokuapp.com/?user=rewio990&theme=tokyonight&hide_border=true)

</div>

## 🏆 里程碑 / Milestones

- ✅ 多款 iOS 应用未签 IPA 云端构建交付，含影视聚合、校园工具、音乐流媒体
  Multiple unsigned iOS IPAs delivered via cloud builds: media aggregator, campus tools, music streaming
- ✅ Android Debug APK 双平台同步构建
  Dual-platform builds with Android debug APKs
- ✅ AIGC 60 秒短片批量创作，2K 光影风格
  Batch AIGC 60-second shorts in 2K light-and-shadow style
- ✅ 开源项目汉化与本地化打包
  Localization and packaging for open-source projects

## 💡 理念 / Philosophy

> **先交能用的东西，再给技术总结。验收只认实测，不认宣传。**
> **Ship something usable first, then explain. Verification over claims, always.**

<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=rewio990&color=blueviolet&style=flat-square&label=Profile+Views)

</div>
