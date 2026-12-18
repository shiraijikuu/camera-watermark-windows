# 授权范围与生效边界 / Licensing Scope — camera-watermark-windows

Camera-WaterMark Windows（Electron 31 + 单文件 HTML5 Canvas 内核）的授权范围说明。全文：

- [`LICENSE`](LICENSE)：PolyForm Noncommercial License 1.0.0（自研核心代码）
- [`LICENSE-MIT`](LICENSE-MIT)：MIT License（白名单部分与历史版本）
- [`COMMERCIAL-WORK-PERMISSION.md`](COMMERCIAL-WORK-PERMISSION.md)：商用作品额外许可
- [`NOTICE`](NOTICE)：Required Notice

版权主体：`Copyright (c) 2026 Shiraijikuu and OpenAI Codex`。

## 1. 生效版本与 Commit 边界

- **历史 MIT 范围**：迁移提交之前的全部提交、Tag（`v3.0`、`v3.0-build12` 等）与已发布 Release（含 NSIS 安装包、便携版及自动更新产物）继续按 MIT 授权；不重写历史、不删除旧 Release/Tag。
- **新生效范围**：许可证迁移提交 `794d4b7`（annotated tag `license-polyform-20261218`）起的自研代码适用 PolyForm Noncommercial License 1.0.0 + 商用作品额外许可；前一提交 `a21f2e6` 为 build20 功能、SW 缓存与 Windows 打包同步。
- 迁移前基线：`5fb0feb5e6b4e92f8c39717d169a6d1de37ea4ac`。旧 `v3.0-build17`～`v3.0-build20` 标签保留在原提交，不移动、不删除；build20 工作区内核已在 `a21f2e6` 中补提交到 `main`。
- 新许可自包含迁移提交的下一个 Windows 发布版本起在 Release 说明中注明；当前 `package.json` 版本仍为 `3.0.0`，不代表已发布的新版本号。

## 2. 授权范围（精确路径）

### 2.1 PolyForm Noncommercial 1.0.0：自研代码

- `index.html`（应用内核与界面；其中内联第三方库的原始许可块除外，见 2.3）；
- `main.js`、`sw.js`、`sync-build.js`、`manifest.json`；
- `package.json` / `package-lock.json` 中**本项目自身**的许可证元数据（`"license": "PolyForm-Noncommercial-1.0.0"`）；依赖包条目仍为各自许可；
- 打包配置与脚本（`build` 配置、图标引用等）。

### 2.2 素材、标识与 MIT 白名单

- `presets/`（Git 跟踪 36 个文件：26 个 `*_w.png` 品牌白色标识与 10 个 `.gif` 动态/参数标识）为相机与手机品牌标识素材。它们是**第三方商标/素材**，不是本仓库可单独 MIT 授权的自有代码；按第 3 节与历史分发状态处理，商标权不随许可证转移。
- `cwm-logo.png`、`cwm.ico`、`icons/` 为本项目自有标识，版权随项目，**商标权保留**。
- `templates/`（`frames.js`、`text-presets.js`、`README.md`、`LICENSE`）为已抽取的自有内置模板**数据**目录，按 MIT License 授权（见 `templates/LICENSE` 与根 `LICENSE-MIT`）；模板渲染、交互、预设持久化等逻辑仍在 `index.html` 内，适用 PolyForm NC 1.0.0。
- 官方 DLC 素材在独立仓库 `camera-watermark-dlc-assets`（MIT + DJI 上游 MIT）。后续新增官方模板包目录将在本文件以精确 glob 追加到 MIT 范围。

### 2.3 第三方代码与依赖

- `index.html` 内联的 JSZip、pako 等库保留其文件内 MIT/双许可声明（约第 348–359、3286 行等位置），不得删除或改写。
- npm 依赖（Electron、electron-builder、electron-updater、Capacitor、heic2any、jszip、piexifjs 等）许可以 `package-lock.json` 及各依赖包内 LICENSE 为准（MIT/ISC/BSD/BlueOak 等）。
- 品牌 Logo 与机型标识的版权/商标归各权利人；本软件仅用于 EXIF 识别、兼容性说明与用户自选水印。

## 3. 商标

MIT 或 PolyForm 均不授予商标权。各品牌名称与图形仅用于说明兼容关系或摄影署名，不代表商标权利人授权、赞助或背书。

## 4. 商用作品许可

使用本软件导出的照片与作品可按《[COMMERCIAL-WORK-PERMISSION.md](COMMERCIAL-WORK-PERMISSION.md)》用于商业摄影、客户交付、自媒体与电商等场景；但不得将软件核心代码本身商业售卖、托管/SaaS 化或嵌入商业产品再分发，除非取得书面商业授权。

## 5. 关于页与安装包声明

- “关于”弹窗许可行（`index.html` 内 `aboutHTML()`）已更新为“核心 PolyForm NC 1.0.0 / 历史版本 MIT”。
- `package.json` 的 electron-builder `build.files` 显式包含 `LICENSE`、`LICENSE-MIT`、`LICENSE-SCOPE.md`、`COMMERCIAL-WORK-PERMISSION.md`、`NOTICE` 与安装页合并文本 `LICENSE-INSTALLER.txt`；NSIS 辅助安装器通过 `nsis.license` 显示 `LICENSE-INSTALLER.txt`（依次为商用作品许可、PolyForm 全文、MIT 全文）。
- 2026-12-18 已在本地重新构建 NSIS 安装包与 portable 包（electron-builder 退出码 0），并核验 `release/win-unpacked/resources/app.asar` 清单包含 `LICENSE`、`LICENSE-MIT`、`LICENSE-SCOPE.md`、`COMMERCIAL-WORK-PERMISSION.md`、`NOTICE`、`LICENSE-INSTALLER.txt` 与 `templates/` 四个文件；未上传 Release。
- 模板抽取后已用无头 Edge/CDP 加载 `index.html`，确认 20 个画框、5 个分类、4 个文字预设可初始化，文字预设套用与画框切换无 JS 异常。
- 不修改水印渲染、EXIF、导出、自动更新等业务逻辑。
