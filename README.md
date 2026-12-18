# Camera-WaterMark — Windows（v3.0）

> **官网 Website**：https://itangxs.top/camera-watermark/ （EXIF 相机水印 · 跨平台落地页）
> **在线试用 Try Online**：https://shiraijikuu.github.io/camera-watermark-pwa/
> **PWA 仓库 PWA Repository**：https://github.com/shiraijikuu/camera-watermark-pwa

[![官网 Website](https://img.shields.io/badge/官网-Website-blue?style=for-the-badge&logo=googlechrome&logoColor=white)](https://itangxs.top/camera-watermark/)
[![在线试用 Try Online](https://img.shields.io/badge/在线试用-Try%20Online-green?style=for-the-badge)](https://shiraijikuu.github.io/camera-watermark-pwa/)
[![GitHub](https://img.shields.io/badge/GitHub-源码-black?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shiraijikuu/camera-watermark)

> 相机照片水印工具 Windows 端：离线读取 EXIF，添加文字 / 图片 / 模糊卡片水印，全分辨率导出。
> 作者：**shiraijikuu**　|　协议：核心代码 PolyForm NC 1.0.0（历史版本 MIT），见 [LICENSE-SCOPE.md](LICENSE-SCOPE.md)；商用作品许可见 [COMMERCIAL-WORK-PERMISSION.md](COMMERCIAL-WORK-PERMISSION.md)

**EN:** Offline camera-photo watermark tool for Windows. Reads EXIF (brand / model / focal / shutter / aperture / ISO / date) and stamps text, image, or blur-card watermarks; brand-logo & parameter-badge presets; 8 themes; three-column UI; full-resolution export (JPG/PNG/WEBP). Built with a single-file HTML5 Canvas kernel running in Electron 31. Ships as NSIS installer + portable exe.

**中文：** Windows 端离线相机照片水印工具。读取 EXIF（品牌 / 型号 / 焦距 / 快门 / 光圈 / ISO / 日期），添加文字 / 图片 / 模糊卡片水印；支持品牌标与参数框预设、8 套主题、三栏 UI；全分辨率导出（JPG/PNG/WEBP）。由单文件 HTML5 Canvas 内核 + Electron 31 构建，发布为 NSIS 安装版 + 便携版。

## 跨平台仓库 / Cross-platform repositories
- **主仓库 / Main:** [shiraijikuu/camera-watermark](https://github.com/shiraijikuu/camera-watermark)
- **PWA 在线版 / PWA:** [shiraijikuu/camera-watermark-pwa](https://github.com/shiraijikuu/camera-watermark-pwa) · [在线试用](https://shiraijikuu.github.io/camera-watermark-pwa/)
- **Android 版 / Android:** [shiraijikuu/camera-watermark-android](https://github.com/shiraijikuu/camera-watermark-android)

## 构建 / Build
```powershell
npm install
npm run build:win          # 同时出 NSIS 安装版 + 便携版 → release\
npm run build:win-portable # 仅便携版
```
- 内核为 `index.html`（含品牌预设 `presets/`）。

## 许可 / License

- 自研核心代码：[PolyForm Noncommercial License 1.0.0](LICENSE)；授权范围、第三方品牌素材与历史 MIT 版本边界见 [LICENSE-SCOPE.md](LICENSE-SCOPE.md)。
- 使用本软件处理、生成的照片与作品可用于商业摄影、客户交付、自媒体等商业活动，见 [COMMERCIAL-WORK-PERMISSION.md](COMMERCIAL-WORK-PERMISSION.md)；该许可不覆盖软件核心代码本身的商业化。
- `templates/` 为已抽取的自有内置模板数据（画框与文字预设），按 [MIT License](templates/LICENSE) 授权；模板渲染与交互逻辑仍属于 PolyForm 核心。
- 已发布的历史版本（Tag/Release）继续按 MIT 授权。`presets/` 内品牌标识为第三方商标/素材，不随版权许可授予商标权。
