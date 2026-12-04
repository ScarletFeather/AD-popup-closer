# AD-popup-closer

一个面向桌面广告弹窗的自动识别与关闭工具。程序通过实时截屏检测屏幕中的广告标识、关闭按钮和“跳过/关闭”等文字按钮，并在 Web 界面中提供实时预览、参数调节、运行统计与日志。

项目采用 **YOLO 目标检测 + OpenCV 多尺度模板匹配 + OCR 文字识别** 的多通道融合方案，既支持模型检测，也支持无模型情况下的模板回退。

## 功能特性

- 实时截屏并以 MJPEG 流方式在浏览器中预览检测结果。
- 融合三种检测通道：
  - **YOLO**：检测自定义类别中的关闭按钮；
  - **模板匹配**：对 `templates/` 下的“×”模板进行多尺度匹配；
  - **OCR**：识别“广告/推广/赞助”等广告标识，以及“跳过/关闭/取消/稍后”等可点击文案。
- 使用非极大值抑制（NMS）合并重复检测框。
- 两阶段过滤：先定位广告区域，再仅在该区域内执行点击，降低误触风险。
- 点击冷却机制：同一屏幕区域在冷却时间内不会重复点击。
- 支持训练数据采集：识别到广告后自动截取广告区域，并生成 YOLO 格式标注。
- 提供模拟广告弹窗，便于端到端测试。
- 可视化查看检测器状态、模板库、检测数、点击数、广告数、采集数和 FPS。
- 配置自动保存到 `config.json`，下次启动时自动加载。

## 运行环境

- 操作系统：推荐 Windows。程序在 Windows 下启用了 DPI 感知，并针对中文字体加载做了兼容。
- Python：Python 3.x，建议 3.10 或更高版本。
- 浏览器：支持 MJPEG 流和现代 JavaScript 的浏览器。
- 可选：Node.js，用于生成课程设计 Word 文档。

## 安装与启动

在项目根目录执行：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

启动后访问：

```text
http://127.0.0.1:5000
```

如果需要使用 YOLO 模型，还需安装：

```powershell
pip install ultralytics
```

将训练好的模型放到 `models/close_button.pt`，或修改 `config.json` 中的 `model_path` 指向已有模型。模型不存在或加载失败时，程序会自动回退到模板匹配和 OCR 通道。

## 快速体验

1. 启动 `app.py` 并打开 Web 界面。
2. 点击“开始检测”，先在实时预览中确认检测框是否正确，此时保持“自动点击关闭按钮”关闭。
3. 点击“弹出测试用广告弹窗”，或在另一个终端运行：

   ```powershell
   python simulate_popup.py
   ```

   该脚本会生成一个包含“广告”标识、“×”关闭按钮和“跳过广告”按钮的模拟弹窗，同时生成 `templates/close_x.png` 模板。
4. 观察 YOLO、模板和 OCR 状态，以及预览画面中的检测框。
5. 确认检测稳定后，打开“自动点击关闭按钮”，测试自动关闭效果。

> 自动点击默认关闭。首次使用或更换检测模型后，建议先只观察预览，确认检测框准确再启用点击。

## 检测流程

`detector.py` 每帧执行以下流程：

1. OCR 通道识别广告标识和动作按钮。OCR 受 `ocr_interval` 节流控制，避免每帧都执行文字识别。
2. YOLO 通道加载 `model_path` 指定的模型，筛选名称命中 `close_labels`、包含 `close` 或包含“关闭”的检测框。
3. 模板匹配通道读取 `template_dir` 中的 `.png`、`.jpg` 和 `.jpeg` 模板，按多组尺度进行 `matchTemplate`。
4. 可点击目标（YOLO、模板、OCR 动作）合并后执行一次 NMS，广告标识单独执行 NMS。
5. 若启用两阶段过滤，则以广告标识为中心，按 `ad_margin_x` 和 `ad_margin_y` 扩展候选区域，只点击中心点位于该区域内的目标。
6. 主程序根据 `click_cooldown` 判断是否点击，并通过 `pyautogui` 模拟鼠标单击。

为兼顾实时性，模板匹配和 OCR 会先把超过 1280 像素宽的截图等比缩小，检测完成后再将坐标映射回原始分辨率。

## 配置说明

程序启动时读取 `config.json`，未提供的字段使用 `config.py` 中的 `DEFAULTS`。Web 界面修改设置后会自动写回 `config.json`。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `confidence` | `0.7` | YOLO 置信度阈值，同时作为模板匹配阈值 |
| `interval` | `0.5` | 检测循环间隔，单位为秒 |
| `click_enabled` | `false` | 是否允许程序实际点击鼠标 |
| `click_cooldown` | `2.0` | 同一区域的点击冷却时间，单位为秒 |
| `model_path` | `models/close_button.pt` | YOLO 模型路径，不存在时自动回退 |
| `template_dir` | `templates/` | 关闭按钮模板目录 |
| `monitor` | `0` | 截图显示器序号，`0` 表示主屏 |
| `close_labels` | 见 `config.py` | YOLO 关闭按钮类别关键词 |
| `ad_keywords` | `广告`、`推广`、`赞助` | OCR 广告标识关键词 |
| `action_keywords` | `跳过`、`关闭`、`取消`、`稍后` | OCR 可点击动作关键词 |
| `two_stage` | `true` | 是否只在广告区域内点击 |
| `ad_margin_x` | `600` | 广告区域水平扩展像素 |
| `ad_margin_y` | `600` | 广告区域垂直扩展像素 |
| `collect_data` | `false` | 是否自动采集训练样本 |
| `dataset_dir` | `dataset/` | 训练样本输出目录 |
| `collect_interval` | `2.0` | 同一广告区域的采集间隔，单位为秒 |
| `ocr_enabled` | `true` | 是否启用 OCR 通道 |
| `ocr_interval` | `0.5` | OCR 识别节流间隔，单位为秒 |

## 训练数据采集

打开“采集训练数据”后，程序会在识别到广告标识时，以标识中心为基准截取周围区域，并输出到：

```text
dataset/images/*.png
dataset/labels/*.txt
```

标注文件采用 YOLO 格式：

```text
<class_id> <x_center> <y_center> <width> <height>
```

坐标均归一化到对应裁剪图像。当前 `dataset/classes.txt` 中包含：

```text
ad
close
dots
action
menu
```

程序自动采集时会将 `ad`、`close`、`action` 分别映射为类别 `0`、`1`、`2`。当前项目的模型目录中未包含预训练权重，如需启用 YOLO 通道，需要自行训练或将已有模型放入 `models/`。

## 项目结构

```text
ad-popup-closer/
├── app.py                 # Flask 服务、Web API、检测线程与点击控制
├── detector.py            # YOLO、模板匹配、OCR 三通道检测与 NMS
├── screen_capture.py      # 基于 mss 的屏幕捕获
├── clicker.py             # 基于 pyautogui 的鼠标点击
├── config.py              # 默认配置与目录常量
├── config.json            # 用户配置
├── simulate_popup.py      # 模拟广告弹窗及模板生成
├── templates/
│   ├── index.html         # Web 页面
│   └── close_x.png        # “×”关闭按钮模板
├── static/
│   ├── app.js             # 前端交互与状态轮询
│   └── style.css          # 页面样式
├── models/                # YOLO 模型目录
├── dataset/
│   ├── images/            # 采集图像
│   ├── labels/            # YOLO 标注
│   └── classes.txt        # 类别名称
└── docgen/                # 课程设计 Word 文档生成脚本
```

## Web API

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/` | 打开控制页面 |
| `GET` | `/api/stream` | 获取 MJPEG 实时预览流 |
| `GET` | `/api/status` | 获取运行状态、配置、统计、日志和检测器状态 |
| `POST` | `/api/start` | 启动检测线程 |
| `POST` | `/api/stop` | 停止检测线程 |
| `POST` | `/api/popup` | 启动模拟广告弹窗 |
| `POST` | `/api/settings` | 更新运行配置并保存 |
| `GET` | `/api/templates` | 列出模板图片 |
| `DELETE` | `/api/templates/<name>` | 删除指定模板 |

## 课程设计文档生成

`docgen/generate.js` 中保存了项目背景、方法、数据、评价指标和参考文献等内容。可使用以下命令生成 Word 文档：

```powershell
cd docgen
npm install
node generate.js
```

脚本当前将文档输出到：

```text
C:/资料/学校/数字媒体导论/项目建议书.docx
```

如需修改输出位置，请编辑 `docgen/generate.js` 末尾的 `outPath`。

## 安全与隐私说明

- 截图、检测和 OCR 均在本地完成，Flask 服务仅监听 `127.0.0.1`。
- 启用自动点击后，程序会移动系统鼠标并点击屏幕坐标，可能影响其他窗口。
- `pyautogui.FAILSAFE` 已启用；紧急情况下，将鼠标快速移动到屏幕左上角即可中止自动化操作。
- 建议保持“两阶段过滤”开启，并根据实际场景调整置信度、广告区域范围和点击冷却时间。
- 请仅在合法、合规且允许自动化的场景中使用本工具。

## 常见问题

**预览中没有画面**

点击“开始检测”后才会持续截屏。可检查 `config.json` 中的 `monitor` 是否指向正确显示器，并确认程序具有屏幕访问能力。

**YOLO 显示未加载**

确认已安装 `ultralytics`，且 `model_path` 指向存在的 `.pt` 文件。模型加载失败不影响模板匹配和 OCR 通道。

**OCR 显示未加载**

确认已安装 `rapidocr_onnxruntime`。未加载时，“广告”“跳过”等文字按钮将无法识别。

**模板检测无结果**

确认 `templates/` 中存在与实际按钮外观接近的 `.png`、`.jpg` 或 `.jpeg` 图片。运行 `simulate_popup.py` 可生成测试模板。

**出现误点击**

先关闭自动点击并检查预览框；提高置信度阈值、开启两阶段过滤并增大点击冷却时间。确认稳定后再启用点击。

**中文字标签显示异常**

程序会依次尝试加载微软雅黑、黑体和宋体。如果系统缺少这些字体，界面中的中文标签可能无法正常显示。
