# FocusGuard AI · 浏览器端实时专注度与坐姿健康监测助手

> 浙江工商大学《人工智能基础与应用》课程期末作品（v4.0 正式版 · 真机标定与自适应眼部基线优化）

- **在线访问（GitHub Pages）**：https://yjj63.github.io/focusguard-ai/
- **GitHub 源代码仓库**：https://github.com/yjj63/focusguard-ai
- **四版本 AI 协作迭代记录**：[docs/iteration_log.md](./docs/iteration_log.md)

![FocusGuard AI 实时监测看板预览](./docs/preview_dashboard.png)

## 1. 项目介绍：这个项目做了一件什么事

学生在宿舍自习、图书馆阅读、上网课或实验室伏案学习时，常在不自觉间出现低头驼背、离屏过近、单手托腮歪头、视线频繁走神和持续闭眼打瞌睡等问题，既容易引发颈椎劳损与视力疲劳，也会降低单位时间学习效率。

传统监测方案要么需要安装本地客户端或专用深度相机，要么把摄像头视频流上传到云端服务器处理，存在跨设备门槛高、依赖后端 API 以及个人影像隐私泄露等隐患。

**FocusGuard AI** 做了一件简单而直接的事：**把深度学习视觉推理搬进纯静态网页，实现“打开链接就能用、视频全程不出本机”的实时专注度与坐姿健康监测助手。**
- **零后端、零 API Key、保护隐私**：将 Google MediaPipe `FaceLandmarker` 模型（3.58 MiB / 3.76 MB）与 WebAssembly 运行时打包至同源静态目录，478 个三维人脸关键点与 52 个面部表情类别系数全部在用户浏览器本地推理，视频画面零上传。
- **跨端可用、无摄像头也可完整评阅**：支持电脑横屏与手机竖屏浏览器（HTTPS 下直接调用摄像头），并内置 **5 场景无摄像头模拟演示模式**，在没有摄像头的台式机上也能完整体验全部检测、曲线、语音与报告导出闭环。

## 2. 核心功能说明

1. **同源本地化深度学习视觉推理**：同源部署 `vision_bundle.mjs`、WASM 运行时与 `face_landmarker.task`（3.58 MiB / 3.76 MB），模型与运行时同源部署，减少对 Google 外链的依赖，自动适配 GPU/CPU 推理（移动端优先稳定的 CPU/WASM 模式）。
2. **7 类坐姿与专注状态实时监测**：
   - **坐姿健康**：基于 478 个三维人脸关键点直接几何解算头部欧拉角，实时监测低头驼背（Pitch）、明显歪头（Roll）、离屏过近（人脸缩放比例 Scale）。
   - **专注与疲劳**：融合 52 个面部表情类别系数（Blendshapes）与个人自适应睁眼纵横比基线，实时监测疲劳闭眼（Blink）、频繁哈欠（Yawn）、视线走神（Yaw）及离开座位（Absent）。
   - **自动校准与公平仲裁**：开启摄像头前 10 帧稳定画面自动静默校准个人坐姿与自然睁眼基线（支持随时点击“校准标准坐姿”手动重校），兼容佩戴与摘除近视眼镜差异；多异常并发时高危疲劳闭眼优先，其余异常按超标严重倍数公平排序。
3. **实时可视化看板与可解释调参**：
   - 纯原生 Canvas 绘制最近 60 秒专注度趋势折线图（含 80 分优良线与 60 分警戒线）与 6 类体态/疲劳异常分布统计条（离开座位作为独立状态单独记录，不计入六类体态/疲劳占比分母）。
   - 提供“宽松 / 标准 / 严格”三档灵敏度预设，并支持低头角度阈值、前倾距屏阈值、疲劳闭眼时长实时滑块微调。
4. **完整学习健康闭环**：
   - 视频窗右下角叠加 **3D 头部姿态方位仪 HUD**，直观映射头部三维偏转。
   - 内置 **番茄专注时钟（25 / 15 / 5 分钟）**、**20-20-20 护眼与颈椎放松 20 秒引导弹窗** 与 **深色/浅色双主题切换**。
   - 支持 **中文语音播报（Web Speech API）/ 轻柔提示音 / 静音** 三种提醒方式；基于 `localStorage` 本地保存最近 12 次学习档案，并支持一键导出 **900×620 高清 PNG 报告图** 与 **TXT 文本报告**。
5. **无摄像头模拟演示模式**：内置“标准专注、低头驼背、离屏过近、疲劳闭眼、左右走神”5 种预设场景，无摄像头环境可直接切换验证算法评分、趋势图与告警联动。

## 3. 快速使用指南

1. **直接在线体验**：用电脑或手机浏览器访问 https://yjj63.github.io/focusguard-ai/ ，等待右上角显示 `AI 模型就绪`。
2. **启动监测**：点击 **开启摄像头**（自然平视约 1 秒自动完成坐姿与眼部基线校准）；若设备无摄像头，点击 **无摄像头模拟演示** 并在下方切换 5 种演示场景。
3. **个性化调节**：在右侧按需开启番茄钟、切换“宽松/标准/严格”预设或微调 3 项阈值滑块，并在监测窗上方选择中文语音/提示音/静音。
4. **放松与复盘**：学习中途可点顶部 **护眼放松** 启动 20 秒倒计时指引；结束后点 **生成报告** 或 **保存至档案**，导出 PNG/TXT 报告并在 **历史档案** 中查看历次专注率变化。

## 4. 本地运行方法

本项目为纯前端原生 ES Modules 工程（零 `node_modules`，无需构建）。因浏览器安全策略限制，ES Module 与 WebAssembly 需通过本地 HTTP 服务访问，**请勿直接双击 `index.html` 打开**：

```bash
# 1. 克隆仓库
git clone https://github.com/yjj63/focusguard-ai.git
cd focusguard-ai

# 2. 使用 Python 3 内置静态服务器启动（推荐）
python -m http.server 8088

# 3. 浏览器访问
# http://localhost:8088
```

也可使用 VS Code 安装 **Live Server** 插件，右键 `index.html` 选择 `Open with Live Server` 启动。如需在手机浏览器调用摄像头，需通过 HTTPS 访问（如本项目的 GitHub Pages 链接）。

## 5. 项目目录结构

```text
focusguard-ai/
├── .nojekyll                                       # 禁用 Jekyll 处理，确保静态资源原样发布
├── index.html                                      # 主页面入口与弹窗结构
├── css/
│   └── style.css                                   # 深/浅双主题与桌面/移动端响应式样式
├── js/
│   ├── app.js                                      # 主控制器（模型加载、帧同步、3D姿态仪HUD、番茄钟与语音）
│   ├── analyzer.js                                 # 478 点 3D 姿态解算、自动校准、自适应眼部基线与公平仲裁引擎
│   ├── charts.js                                   # 原生 Canvas 60 秒趋势折线图与 900×620 PNG 报告导出
│   ├── demo.js                                     # 无摄像头 5 场景模拟演示渲染引擎
│   └── storage.js                                  # 基于 localStorage 的本地历史学习档案（最近 12 次）
├── assets/
│   ├── mediapipe/
│   │   ├── vision_bundle.mjs                       # 同源本地化 MediaPipe Tasks Vision JS 模块
│   │   └── wasm/
│   │       ├── vision_wasm_internal.js             # WASM SIMD 加载脚本
│   │       ├── vision_wasm_internal.wasm           # WASM SIMD 推理核心
│   │       ├── vision_wasm_nosimd_internal.js      # WASM 非 SIMD 兼容加载脚本
│   │       └── vision_wasm_nosimd_internal.wasm    # WASM 非 SIMD 兼容推理核心
│   └── models/
│       └── face_landmarker.task                    # 本地人脸关键点深度学习模型（3.58 MiB / 3.76 MB）
├── docs/
│   ├── iteration_log.md                            # 四版本 AI 协作关键迭代节点记录
│   └── preview_dashboard.png                       # 系统界面预览图
└── README.md                                       # 项目介绍与运行说明
```

## 6. 版本迭代摘要

本项目按“一个核心问题对应一个独立版本”完成四轮迭代（详录见 [docs/iteration_log.md](./docs/iteration_log.md)）：
- **v1.0 基础原型版**：完成同源 WASM 模型打包、基础姿态评分与无摄像头 5 场景演示。
- **v2.0 可视化增强版**：新增原生 Canvas 60 秒趋势折线图、6 类异常分布统计、三档灵敏度滑块、中文语音播报与 PNG/TXT 报告导出。
- **v3.0 学习闭环与上线版**：新增 3D 姿态仪 HUD、番茄专注钟、20-20-20 护眼弹窗、本地历史档案与深浅双主题，完成 GitHub Pages 强制 HTTPS 上线。
- **v4.0 真机排错定稿版**：修复 iPhone 移动端摄像头约束与 120Hz 重复喂帧假死，重构为 478 点 3D 关键点直算欧拉角、前 10 帧自动校准、自适应个人睁眼基线与多异常严重度公平仲裁，通过核心算法边界单元测试。

## 7. GitHub Pages 部署步骤

1. 将本仓库全部文件推送至公开仓库的 `main` 分支根目录。
2. 进入仓库 **Settings → Pages**，`Source` 选择 `Deploy from a branch`，`Branch` 选择 `main` 与 `/ (root)` 后点击 **Save**。
3. 等待约 1–2 分钟并勾选 **Enforce HTTPS**，即可通过 `https://<你的用户名>.github.io/<仓库名>/` 公网访问。
