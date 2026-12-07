# Photosynthesis — Source download

完整可运行源码请下载 **[Photosynthesis-GitHub.zip](Photosynthesis-GitHub.zip)**，完整解压后进入 `Photosynthesis-GitHub` 文件夹，再按下面的说明启动。

仓库中的 ZIP 包含主工具、演示网站、模型、字体、依赖文件和启动脚本。

# Photosynthesis

城市光景转译为声音与轨迹的本地交互网站，以及用于介绍项目的独立演示网站。

## 两个网站

| 网站 | 文件夹 | 地址 | 用途 |
| --- | --- | --- | --- |
| 主工具 | `instrument/` | <http://127.0.0.1:8102/> | 导入视频，车辆追踪，Memory / Orbit / Trace，声音和档案 |
| 演示网站 | `film-studio/` | <http://127.0.0.1:8103/> | 11 页演示，导入图片和视频，调整排版，录制介绍 |

**先把 ZIP 完整解压，再启动。不要在压缩包里直接运行，也不要双击 index.html。**

## 只打开演示网站：不需要安装模型依赖

安装 Python 3，然后在解压目录打开终端：

```sh
python run.py film
```

macOS / Linux 可使用 `python3 run.py film`。Windows 可双击 `START_FILM.cmd`。

终端保持打开。按 Ctrl+C 停止这次启动的网站。若端口已占用，说明之前的网站服务仍在运行；先关闭旧服务，不必反复点击启动。

## 打开主工具：首次安装 Python 依赖

建议使用单独的虚拟环境。主工具需要 PyTorch、Ultralytics、OpenCV、NumPy、lap 和 Pillow；首次安装需要网络与足够的磁盘空间。

Windows：

```powershell
py -3 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe run.py instrument
```

macOS / Linux：

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python run.py instrument
```

Windows 也可以先双击 `INSTALL_WINDOWS.cmd`，完成后双击 `START_INSTRUMENT.cmd`。

`python run.py both` 同时启动两站；`python run.py film --check` 检查文件；`python run.py instrument --check` 检查主工具依赖和模型。

模型位置：`instrument/models/yolo26n.pt`。运行主工具不需要 TouchDesigner、TD MCP、Ableton Live 或 VCV Rack。当前主工具以本地 Python 推理、浏览器 Web Audio 合成为主，不能将其描述成已经连接了 Ableton。

## 主工具怎么用

1. 点击 `[+ VIDEO]` 或双击主视频区域，选择本地视频。推荐先用两分钟左右的片段。
2. 点击播放。`LIVE` 持续检测当前画面；`CACHE` 为选定片段预处理数据，最长 120 秒。CPU 上速度取决于画面分辨率和模型。
3. 调整三个独立窗口的裁剪范围和效果参数。`LINK` 决定是否关联裁剪。
4. **Memory**：检测车辆与追踪 ID，裁出车辆图像，叠加运动记忆、连接线和旋转。
5. **Orbit**：从亮光斑生成节点与回环，箭头经过节点触发声音。
6. **Trace**：按颜色、亮度和光点变化生成光柱、符号与声音事件。
7. 声音区调整音量、静音及音色混合；暂停或 STOP ALL 停止声音。FILE 可导入音频，与视频时钟播放。
8. 播放积累轨迹后填写地点和名称，保存 study。档案区展示 MAP，`A History of Light` 将档案组合进三维空间。

注意：YOLO26n 默认模型检测车辆；Orbit / Trace 的亮度和颜色处理不等于语义分类，不能自动保证每个光点是窗户、车灯或真实光源。检测会漏检、重复或换 ID。城市合成示例标为 Synthetic study，不是实测城市记录。

## 演示网站怎么用

- 左右箭头翻页；空格播放 / 暂停。默认 11 页、总长三分钟，时长面板可逐页修改。
- 双击窗口、点击 `+` 或拖入图片 / 视频。素材网格支持多选图片依次填入。
- 裁剪支持缩放、横向与纵向移动。视频默认静音，可点击音符按钮开启。
- 第 1、7 页按当前设计保留背景；第 9 页左侧视频、右侧六张图片；第 10 页视频下方是光到声音工作流。
- `Adjust` / A 打开调整键：选择窗口或文字，拖动移动柄和八个缩放柄；也可输入 X、Y、Width、Height。
- 可新增文字，修改内容、字号、颜色、行距、字距、字重、对齐和边框，或删除 / 撤销 / 恢复元素。
- `Finish / hide all controls` 隐藏编辑控件；H 恢复。F 全屏，浏览器 F11 也可用于隐藏边框。
- PDF 按钮用于静态导出；视频在 PDF 中只有静帧，不会播放。录制影片请使用屏幕录制工具。

## 保存与恢复：务必阅读

图片 / 视频、study、排版和配置有一部分保存在**当前浏览器、当前地址的 IndexedDB / localStorage**中。复制网站文件夹，并不会自动复制这些浏览器数据。Edge、Chrome 和 Codex 内置浏览器互不共享。

1. 在原浏览器打开主工具的 <http://127.0.0.1:8102/backup.html>，下载 instrument 浏览器备份。
2. 在原浏览器打开演示站的 <http://127.0.0.1:8103/backup.html>，下载 film-studio 浏览器备份。
3. 在新电脑启动对应网站，用新浏览器打开对应 `backup.html`，选择 JSON 恢复。
4. 刷新网站。主工具播放原视频时，仍可能需要重新选择原始视频。

备份中的音频和演示站导入媒体会保留。主工具的裁图 URL 还可能依赖 `instrument/cache/`；使用本地备份包中随附的缓存，或重新分析原视频。仅 Export layout 不含图片 / 视频文件，它不是完整备份。

## 源码包与本地备份包

**GitHub 源码包**包含两站源代码、字体与授权、PDF 前端依赖、YOLO26n 模型、小体积示例视频 / 音频，以及启动文件和说明。它不包含 Python 环境、检测缓存、大型 FFmpeg 可执行文件和浏览器私有备份。

**本地备份包**保留当前网站目录中的模型、示例、检测裁图 / 缓存、FFmpeg、导出 PDF / PNG / SRT，以及单独采集的浏览器数据。它不是跨平台免安装版；迁移后仍建议重新安装 Python 依赖。

原始训练数据集、TD / Live 工程，以及网站目录外的原视频不属于这两个网站的运行目录，未复制进源码仓库。已有视频、模型和图像来源清单见 `docs/CONTENT_INVENTORY.json`；需要迁移原视频时，请自行保留原文件。

## 上传 GitHub

解压源码包，进入仓库根目录：

```sh
git init
git add .
git commit -m "Add Photosynthesis websites and documentation"
git branch -M main
git remote add origin https://github.com/YOUR_NAME/YOUR_REPOSITORY.git
git push -u origin main
```

先在 GitHub 创建一个空仓库，再替换上面的地址。仓库地址：https://github.com/YuanRuohan/photosynthesis-light-sound 。本地浏览器备份及大型缓存不公开上传。

`.gitignore` 排除了运行缓存、Python 环境、私有备份、导出物和日志。不要将本地备份 ZIP 再上传到源码仓库。

GitHub Pages 只能承载静态演示界面；主工具的 Python / YOLO 接口不能仅靠 GitHub Pages 运行。若更改网站端口或地址，浏览器数据不会自动跟随迁移。

## 故障处理

| 情况 | 处理 |
| --- | --- |
| 页面打不开 | 保持启动终端运行；检查地址、端口和启动报错 |
| 缺少 Python 包 | 在启动所用的同一 Python 环境执行 `pip install -r requirements.txt` |
| 找不到模型 | 检查 `instrument/models/yolo26n.pt` |
| 新电脑没有原来的素材 / 档案 | 用原浏览器导出的 JSON 在 `backup.html` 恢复 |
| 视频很卡 | 先缩短片段 / 降低分辨率，或使用 CACHE；实时推理速度和画面帧率不是一回事 |
| 没声音 | 主动点击播放，检查浏览器静音、页面音量、FILE / SYNTH 模式 |
| 保存一直显示渲染音频 | 原有离线音频渲染可能较慢；先用 `backup.html` 备份已存数据，勿反复点击保存 |
| FFmpeg 不可用 | 安装 requirements 中的 imageio-ffmpeg，或在 PATH 安装 FFmpeg |

## Attribution

OpenMono / OpenMono Nerd 字体许可随文件附带。Ultralytics / YOLO、前端 PDF 库、FFmpeg 和示例素材保留各自的许可；详见 `docs/THIRD_PARTY.md`。此包没有替用户重新授予全部内容的开源许可。
