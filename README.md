# 批量改图片 DPI（Batch DPI Converter）

> 一键将文件夹内所有图片批量设置为指定 DPI（默认 600），告别投稿前手动改图。

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue.svg)](https://www.python.org/)
[![Pillow](https://img.shields.io/badge/Pillow-required-yellow.svg)](https://pillow.readthedocs.io/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](#许可协议)

---

## 为什么需要这个工具

做学术论文、投期刊的朋友都懂：图片 DPI 这事儿平时不起眼，投稿时真能急死人。

- 大部分期刊要求 **300 DPI** 以上
- 部分期刊与学位论文要求 **600 DPI**
- 而 ArcGIS 出图、截图默认往往是 **72 / 96 DPI**

每张图都打开 PS 改一遍？几百张图能改到手抽筋。这个小工具帮你一键搞定。

> ⚠️ **重要提示**：改 DPI 是修改图片的"打印清晰度标识"元数据，**不改变图片像素本身**。如果原图分辨率太低，请先在数据源处生成更高分辨率的原始图。

---

## 特性

- 🚀 **批量处理**：一次处理整个文件夹的图片
- 📁 **自动目录管理**：自动创建 `input` / `output` 目录
- 🎯 **格式过滤**：只处理 PNG / JPG / JPEG，其他文件自动跳过
- 🛡️ **异常容错**：单张图片失败不影响其他图片继续处理
- 🖥️ **跨平台**：Windows / macOS / Linux 均可使用
- 📊 **可视化进度**：实时显示处理结果与统计

---

## 环境要求

- Python 3.7+
- Pillow 库

### 安装依赖

```bash
pip install Pillow
```

---

## 快速开始

### 1. 准备目录

在项目根目录下新建两个文件夹：

```
batch-dpi-converter/
├── dpi_converter.py    # 主脚本
├── input/              # 把要处理的图片放进此文件夹
└── output/             # 处理完自动生成在此文件夹
```

### 2. 放入图片

将所有需要修改 DPI 的图片复制到 `input/` 文件夹。

### 3. 运行脚本

```bash
python dpi_converter.py
```

### 4. 查看结果

处理完成后，到 `output/` 文件夹取用即可。控制台会输出类似：

```
开始批量处理图片 DPI...

✓ 完成: figure1.png → DPI 600
✓ 完成: figure2.jpg → DPI 600
跳过（非图片格式）: notes.txt

--------------------------------------------------
处理完成！成功: 2 张，跳过: 1 个
输出目录: /your/path/to/output
--------------------------------------------------
```

---

## 配置项说明

打开 `dpi_converter.py`，顶部有 4 个可调参数：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `INPUT_FOLDER` | `./input` | 输入文件夹路径 |
| `OUTPUT_FOLDER` | `./output` | 输出文件夹路径 |
| `TARGET_DPI` | `(600, 600)` | 目标 DPI，建议 300（普通印刷）或 600（论文） |
| `JPG_QUALITY` | `95` | JPG 画质（1-95），95 几乎无损 |

---

## 验证 DPI 是否修改成功

### Windows

右键图片 → 属性 → 详细信息 → 查看「水平分辨率 / 垂直分辨率」

### macOS

打开「预览」→ 工具 → 显示检查器 → 查看 DPI 信息

### 通用方法（任意系统）

使用 Python 检查：

```python
from PIL import Image
img = Image.open("output/figure1.png")
print(img.info.get("dpi"))  # 输出 (600, 600)
```

---

## 支持的图片格式

| 格式 | 后缀 | 说明 |
|------|------|------|
| PNG | `.png` | 无损格式，直接设 DPI，画质无损失 |
| JPG | `.jpg` / `.jpeg` | 有损格式，建议 quality=95 |
| TIFF | `.tif` / `.tiff` | 需在代码中追加对应后缀 |

### 启用 TIFF 支持

修改脚本中的格式判断行：

```python
if ext not in ('.png', '.jpg', '.jpeg', '.tif', '.tiff'):
```

---

## 常见问题

### Q1: 处理后图片大小会变吗？

不会。改 DPI 只修改元数据标识，不改变像素尺寸，所以文件大小基本不变。

### Q2: 小图改完 DPI 打印依然模糊？

是的，因为原图像素就少。建议在数据源处（如 ArcGIS、Matplotlib、R）直接导出高分辨率图。

### Q3: 提示「文件被占用」错误？

图片正在被 PS / 画图等软件打开，关闭后重试即可。

### Q4: 支持中文文件名吗？

支持。脚本使用 `os.path.join` 进行路径拼接，跨平台兼容中文路径。

### Q5: 处理速度如何？

几百张图片通常只需几秒钟，比 Photoshop 批处理快得多。

---

## 项目结构

```
batch-dpi-converter/
├── README.md            # 本文档
├── SKILL.md             # Trae IDE Skill 定义
├── dpi_converter.py     # 主脚本（基于 SKILL.md 中的代码）
├── input/               # 输入目录（用户放置待处理图片）
└── output/              # 输出目录（自动生成）
```

---

## 技术原理

Pillow 库在保存图片时支持传入 `dpi` 参数：

```python
from PIL import Image

# 核心：save 时传 dpi 参数
img.save("output.jpg", dpi=(600, 600), quality=95)
```

就这么简单。整个脚本的本质就是**遍历文件夹 + 调用 Pillow 的 save 方法**。

---

## 适用场景

- 📚 学术论文、学位论文、期刊投稿
- 🗺️ GIS / 遥感专题图出图
- 📊 科研报告、技术文档配图
- 🖼️ 设计稿、印刷物料的 DPI 调整

---

## 致谢

- 脚本思路与原始实现：[cnblogs.com/Laurentianelle/p/20431495](https://www.cnblogs.com/Laurentianelle/p/20431495)
- 图片处理库：[Pillow (PIL Fork)](https://pillow.readthedocs.io/)

---

## 许可协议

MIT License - 自由使用、修改、分发