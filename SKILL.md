---
name: "batch-dpi-converter"
description: "批量修改图片 DPI 的 Python 工具。Invoke when user wants to batch convert image DPI (e.g., 72/96 → 300/600) for academic papers, journal submissions, thesis requirements, GIS/remote sensing exports, or print production. Triggers on phrases like '批量改图片 DPI', '改 DPI', '把图片 DPI 改成 600', '图片 DPI 不够', '论文要 300/600 DPI', '投稿图片清晰度', 'ArcGIS 出图 DPI 太低', 'batch set image DPI', 'change image resolution metadata', 'convert image to 600 dpi', 'print-ready DPI', '提高图片打印清晰度', '论文配图 DPI', '期刊投稿 DPI', '学位论文图片分辨率'."
---

# 批量改图片 DPI（Batch DPI Converter）

## 用途

- 一键将文件夹中的所有图片（PNG / JPG / JPEG）批量设置为指定 DPI（默认 600）
- 适用于学术论文、期刊投稿、学位论文等需要 300 / 600 DPI 高清图的场景
- 仅修改图片的 DPI 元数据标识，不改变图片像素尺寸，处理速度极快
- 适合 GIS / 遥感、Matplotlib / R 出图、ArcGIS 导出图等大批量图片后期处理

## 适用场景与触发词

当用户出现以下任一意图时，应触发本 skill：

**中文触发词：**
- 「批量改图片 DPI」「把图片 DPI 改成 600/300」
- 「论文图片 DPI 不够」「投稿要 300/600 DPI」
- 「用 Python 批量处理图片分辨率标识」
- 「ArcGIS 出图 DPI 太低」「批量提升图片打印清晰度」
- 「提高图片打印清晰度」「论文配图 DPI」「期刊投稿 DPI」
- 「学位论文图片分辨率」「图片清晰度不够」

**英文触发词：**
- "batch set image DPI" / "batch convert image DPI"
- "change image resolution metadata" / "convert image to 600 dpi"
- "print-ready DPI" / "journal submission image DPI"

## 环境依赖

```bash
pip install Pillow
```

- Python 3.7+
- Pillow（PIL Fork）库

## 使用方法

### 1. 准备目录结构

```
batch-dpi-converter/
├── SKILL.md             # 本文件（内含完整脚本）
├── README.md            # 项目说明
├── input/               # 把要处理的图片放进此文件夹（需手动创建）
└── output/              # 处理完成后的图片输出到此（脚本自动创建）
```

### 2. 保存脚本

将下方「核心代码」完整保存为 `dpi_converter.py`，放在项目根目录。

### 3. 放入图片

将所有需要修改 DPI 的图片复制到 `input/` 文件夹。

### 4. 运行脚本

```bash
python dpi_converter.py
```

### 5. 验证结果

- **Windows**：右键图片 → 属性 → 详细信息 → 查看「水平分辨率 / 垂直分辨率」
- **macOS**：打开「预览」→ 工具 → 显示检查器 → DPI 信息
- **通用方法（任意系统）**：用 Python 验证

```python
from PIL import Image
img = Image.open("output/figure1.png")
print(img.info.get("dpi"))  # 输出 (600, 600) 即表示成功
```

## 配置项说明

打开 `dpi_converter.py`，顶部有 4 个可调参数，按需修改即可：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `INPUT_FOLDER` | `r"./input"` | 输入文件夹路径，建议使用 `r"..."` 原始字符串避免转义问题 |
| `OUTPUT_FOLDER` | `r"./output"` | 输出文件夹路径，脚本会自动创建 |
| `TARGET_DPI` | `(600, 600)` | 目标 DPI，常见选择：300（普通印刷） / 600（论文/期刊） |
| `JPG_QUALITY` | `95` | JPG 画质（1-95），95 几乎无损；不要用 Pillow 默认的 75 |

## 控制台输出示例

```
开始批量处理图片 DPI...

✓ 完成: figure1.png → DPI 600
✓ 完成: figure2.jpg → DPI 600
✗ 失败: corrupted.png | 错误信息: cannot identify image file
跳过（非图片格式）: notes.txt

--------------------------------------------------
处理完成！成功: 2 张，跳过: 2 个
输出目录: /Users/zhushuyan/AISkills/batch-dpi-converter/output
--------------------------------------------------
```

## 核心代码

```python
# -*- coding: utf-8 -*-
"""
批量改图片 DPI 工具
功能：将指定文件夹内的图片批量设置为目标 DPI（默认 600）
依赖：pip install Pillow
作者：基于 cnblogs.com/Laurentianelle/p/20431495 整理
"""

from PIL import Image
import os

# ========== 在这里修改配置即可 ==========
# 输入文件夹路径：把要处理的图片放到该目录下
INPUT_FOLDER = r"./input"

# 输出文件夹路径：处理完成后图片会保存到这里
OUTPUT_FOLDER = r"./output"

# 目标 DPI：学术论文/学位论文常用 600，普通印刷可用 300
TARGET_DPI = (600, 600)

# JPG 图片保存质量（1-95，建议 90-95；数值越大画质越好，文件也越大）
JPG_QUALITY = 95
# =====================================


def convert_dpi():
    """执行批量 DPI 转换的核心函数"""
    # 自动创建输出文件夹（exist_ok=True 避免重复创建报错）
    os.makedirs(OUTPUT_FOLDER, exist_ok=True)

    # 统计计数器：成功数 / 跳过数
    count_ok = 0
    count_skip = 0

    print("开始批量处理图片 DPI...\n")

    # 遍历输入文件夹中的所有文件
    for filename in os.listdir(INPUT_FOLDER):
        filepath = os.path.join(INPUT_FOLDER, filename)

        # 跳过子文件夹，只处理文件
        if not os.path.isfile(filepath):
            continue

        # 获取文件后缀并转小写，避免 .JPG / .Jpg 大小写不一致漏处理
        ext = os.path.splitext(filename)[1].lower()

        # 仅处理支持的图片格式，其他文件跳过
        if ext not in ('.png', '.jpg', '.jpeg'):
            count_skip += 1
            print(f"跳过（非图片格式）: {filename}")
            continue

        # 使用 try/except 捕获异常（如图片损坏、文件被占用等），保证后续图片能继续处理
        try:
            # 以二进制读模式打开图片，处理完毕后自动关闭（with 语句）
            with Image.open(filepath) as img:
                # 构建保存参数：DPI 是核心参数
                params = {'dpi': TARGET_DPI}

                # JPG 是有损格式，需要额外指定画质和降采样方式
                if ext in ('.jpg', '.jpeg'):
                    params['quality'] = JPG_QUALITY  # 画质参数：95 几乎无损
                    params['subsampling'] = 0        # 关闭色度降采样，提升画质

                # PNG 是无损格式，直接设 DPI 即可
                # 调用 Pillow 的 save 方法写入输出文件夹
                img.save(
                    os.path.join(OUTPUT_FOLDER, filename),
                    **params
                )

            count_ok += 1
            print(f"✓ 完成: {filename} → DPI {TARGET_DPI[0]}")

        except Exception as e:
            # 处理失败（如图片损坏、被 PS 等软件占用）不影响其他图片
            count_skip += 1
            print(f"✗ 失败: {filename} | 错误信息: {e}")

    # 输出最终统计信息
    print("\n" + "-" * 50)
    print(f"处理完成！成功: {count_ok} 张，跳过: {count_skip} 个")
    print(f"输出目录: {os.path.abspath(OUTPUT_FOLDER)}")
    print("-" * 50)


if __name__ == "__main__":
    convert_dpi()
```

## 技术原理

Pillow 库在 `img.save()` 时支持传入 `dpi` 参数，会将该值写入图片文件的元数据区域：

```python
# 核心：save 时传 dpi 参数
img.save("output.jpg", dpi=(600, 600), quality=95)
```

DPI（Dots Per Inch，每英寸点数）是图片的「打印清晰度标识」，与「像素总数」是两个独立概念：

- **DPI** = 每英寸打印多少个点（元数据，告诉打印机/编辑器如何「理解」这张图的清晰度）
- **像素 (width × height)** = 图片实际包含的像素总数（决定图像能放大到多大）

本工具**只修改 DPI 元数据，不改变像素**，所以：

- ✅ 文件大小基本不变
- ✅ 处理速度极快（仅写元数据，无需重新编码像素）
- ❌ 无法把小图「变清晰」——如原图是 800×600 像素，无论 DPI 设为多少都变不出 4K 画质

> ⚠️ **关键提醒**：如果原图本身像素太少，请回到数据源（ArcGIS / Matplotlib / R / Origin 等）处导出更高分辨率的原始图，再用本工具调整 DPI 标识。

## 支持的图片格式

| 格式 | 后缀 | 说明 |
|------|------|------|
| PNG | `.png` | 无损格式，直接设置 DPI，画质无损失 |
| JPG | `.jpg` / `.jpeg` | 有损格式，建议 quality=95 + subsampling=0，画质损失极小 |
| TIFF | `.tif` / `.tiff` | 需在代码的 `ext not in` 判断中追加对应后缀（见下文） |

### 启用 TIFF 支持

修改脚本中的格式判断行：

```python
# 将
if ext not in ('.png', '.jpg', '.jpeg'):
# 改为
if ext not in ('.png', '.jpg', '.jpeg', '.tif', '.tiff'):
```

## 容错机制说明

脚本使用 `try/except` 包裹单张图片的处理逻辑，**单张图片失败不会中断整个批处理**：

| 失败原因 | 表现 | 解决方法 |
|----------|------|----------|
| 图片损坏 / 截断 | `✗ 失败: xxx.png \| cannot identify image file` | 重新获取原图 |
| 文件被 PS / 画图占用 | `✗ 失败: xxx.jpg \| Permission denied` | 关闭占用软件后重试 |
| 非图片格式 | `跳过（非图片格式）: notes.txt` | 正常跳过，无需处理 |
| 输出目录无写权限 | 所有图片都失败 | 更换输出目录或赋予写权限 |

## 常见问题与注意事项

1. **改 DPI ≠ 改像素**：本工具只修改图片的 DPI 元数据标识，不会把小图强行放大。如需真正提升清晰度，请先用合适的方式生成更高分辨率的原始图。
2. **JPG 必须设 quality=95**：Pillow 默认的 `quality=75` 会让图片明显变糊。本脚本中已用 `quality=95` + `subsampling=0`（关闭色度降采样）保证画质。
3. **大小写兼容**：脚本中已用 `.lower()` 统一转小写，`.JPG` / `.Jpg` / `.jpg` 都能正确识别。
4. **中文文件名**：完全支持。脚本使用 `os.path.join` 进行路径拼接，跨平台兼容中文路径。
5. **文件被占用**：若图片在 PS / 画图 / 微信等软件中打开，保存会失败，关闭对应软件后重试即可。
6. **TIFF 格式**：如需处理 `.tif` / `.tiff`，在 `if ext not in ('.png', '.jpg', '.jpeg'):` 后追加 `'.tif', '.tiff'` 即可。
7. **处理后图片大小基本不变**：因为只改元数据，不重新编码像素。
8. **极快的处理速度**：几百张图片通常只需数秒（仅 I/O 操作），比 Photoshop 批处理动作快得多。

## 性能参考

- **几百张图片**通常只需数秒即可处理完成
- 比 Photoshop 批处理动作更快，且无需打开 PS
- 适合 GIS / 遥感 / 论文配图 / 期刊投稿等大批量图片处理场景
- 瓶颈在磁盘 I/O，SSD 上速度更快

## 适用场景

- 📚 学术论文、学位论文、期刊投稿（300 / 600 DPI）
- 🗺️ GIS / 遥感专题图出图（ArcGIS 默认 96 DPI 提升到 600）
- 📊 科研报告、技术文档配图
- 🖼️ 设计稿、印刷物料的 DPI 调整
- 📈 Matplotlib / R / Origin 默认出图 DPI 提升

## 致谢与许可

- 脚本思路与原始实现：[cnblogs.com/Laurentianelle/p/20431495](https://www.cnblogs.com/Laurentianelle/p/20431495)
- 图片处理库：[Pillow (PIL Fork)](https://pillow.readthedocs.io/)
- 许可协议：MIT License - 自由使用、修改、分发
