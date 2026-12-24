<div align="center">

<img src="hdr-icon.png" width="120" alt="Xiao HDR 图标">

# Xiao HDR

**给普通图片加上真 HDR 增益图**

iOS 原生 · 液体玻璃 · 海盐蓝 · 本地处理

</div>

---

## 它能做什么

把 SDR 图片转换成带 HDR 增益图（Gain Map）的真 HDR 图片，在支持 HDR 的屏幕上高光更亮、层次更立体；在普通屏幕上也能正常显示。

- **真 HDR 增益图** — Core Image 生成 `hdrImage` + `hdrGainMapAsRGB`，不是滤镜拉亮
- **强度滑杆** — HDR 强度自己调
- **对比预览** — 原图 / HDR 效果随时对比
- **批量转换** — 多选图片一次转完存回相册
- **HEIC / JPEG** — HEIC 为主导出，JPEG Ultra HDR 尝试并回读验证
- **已是 HDR 自动识别** — 检测到已有增益图可跳过
- **本地处理** — 不上传、不联网，免费无水印无内购

## 系统要求

- iOS 26 及以上（iOS 27 SDK 编译）
- 未签名 IPA，需自签安装

## 下载

到 [Releases](https://github.com/Xiao-LD/hdr-tool/releases) 下载最新版 `XiaoHDR-unsigned.ipa`，自签后安装。

## 技术

- SwiftUI 原生，零第三方依赖
- XcodeGen 工程定义，GitHub Actions 编译未签名 IPA
- Bundle ID：`com.xiao.hdrtool`

---

<div align="center">

Designed by @Xiao

</div>
