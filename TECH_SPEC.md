# 9:16 手机锁屏动态壁纸工程技术规范 / Mobile Wallpaper Technical Spec

本仓库（`h5-wallpapers-mobile`）与 PC 旗舰库（[`h5-wallpapers`](https://github.com/ricedebucat-glitch/h5-wallpapers)）完全解耦，专注原生 9:16 手机锁屏与竖屏副屏动态壁纸。

## 1. 构图与审美红线
- **原生 9:16 构图**：直接按 `1088×1920`（裁切为 `1080×1920`）原生生成，严禁将 16:9 横屏壁纸粗暴居中裁切。
- **锁屏时钟防遮挡**：顶部自然保留深暗天花板/夜空负空间，护眼不刺眼；严禁靠强行顶部扩图破坏原有光线与色温一致性。
- **细节多，但整体克制**：零廉价粒子、零多余 UI 水印。

## 2. 动效与光学渲染管线
- **视频底座**：Updream Kling 4.5（`kling-v4-5`，首尾同图无缝闭环）；实测帧率节拍（`c2`/`c3`）后提取唯一关键帧（如 8fps on-threes 提取精确 40 帧），使用纯 float32 `t=0.5` 二分 8× 光流引导 RIFE 4.7 插帧至 `320f @ 60fps`（5.333s），拼接两遍形成 `640f`（10.667s）基础大循环。
- **2K 超分与静态硬锁**：`RealESRGAN_x4plus_anime_6B` 4× 超分下采至 `1440×2560` + 25% Bicubic 混合；背景与乐器等静态区硬锁在 2K 母带，零闪烁。
- **离线物理光学层**：Blender 4.5.9 LTS Cycles OptiX 64spp 线性光传输基元（`16-bit Half-Float Linear OpenEXR`），在 CUDA Linear RGB 空间按多谐波非线性 `tanh` 曲线叠加，彻底消除逐帧降噪闪烁。

## 3. 四档交付规格与零损 64 秒母版
| 档位 | 分辨率 / 帧率 | 编码 Profile | 时长 | 说明 |
|---|---|---|---|---|
| **2K 静态原图** | `1440×2560` | PNG | 静帧 | 放仓库正文 + Release，手机浏览直接保存 |
| **10.67s 轻量无缝环** | `1080×1920 @ 60fps` | H.264 **Main L4.2** (~25 MB) | `640f` (10.67s) | 无声、无黑场；兼容三星 15s 限制、iOS 实况转换、鸿蒙/MIUI 及 WE 移动端 |
| **64.0s 通用循环母版** | `1080×1920 @ 60fps` | H.264 **Main L4.2** (~150 MB) | `3840f` (64.0s) | FFmpeg `-f concat -c copy` 严格 6 整周期零损直拼，无黑场、无声 |
| **64.0s 2K60 满血母版** | `1440×2560 @ 60fps` | H.264 **High** (~244 MB) | `3840f` (64.0s) | FFmpeg `-f concat -c copy` 严格 6 整周期零损直拼，专供 2K 高刷旗舰与副屏 |

## 4. 仓库分层规范
- **Git 仓库正文**：仅存放轻量化 `README.md`、`TECH_SPEC.md`、720×1280 预览图与 2K 静态 PNG（~4 MB/张），保持克隆与手机浏览秒开。
- **GitHub Releases**：统一承载所有大体积动态 MP4 与 WE 移动端 ZIP 包（单文件支持至 2 GB，提供手机端直链一键下载）。
- **严格解耦**：手机竖屏资源**不放入** PC 端 `h5-wallpapers` 与 Antigravity 4K 静帧主题包 `h5-wallpapers-agy-themes-static`。
