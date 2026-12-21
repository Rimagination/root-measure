<p align="center">
  <img src="assets/root-measure-product-infographic.png" alt="根系测量" width="720">
</p>

<div align="center">

# root-measure

**简体中文** · [English](./README.en.md)

<a id="中文"></a>

<a id="chinese"></a>

**批量分析根系扫描图像，导出根长、直径和表面积等指标。** Root Measure 把 RhizoVision Explorer 接入 Codex 和命令行。先核对扫描 DPI 或每毫米像素数，再解释实际长度和面积。

当前版本 `0.2.0-beta`

[快速开始](#快速开始) · [输出内容](#输出内容) · [公开数据复现](#公开数据复现)

</div>

先将 `viewer.html` 中的分割轮廓与原图对照，再按文件名检查 `features.csv` 中的记录。

## 快速开始

在 Windows 上用 Codex 安装插件。下文中的 `<plugin-root>` 需换成实际插件路径。

### 面向 Codex 用户

如果你通常是直接让 Codex 帮你安装和分析，推荐这样用。

#### 从 GitHub 安装并校验

告诉 Codex：

```text
安装以下 Codex 插件，并用 release-check 验证安装。
https://github.com/Rimagination/root-measure
```

安装后运行：

```powershell
<plugin-root>\bin\root-measure.cmd release-check
```

通过时应看到 `status: pass`。

如果 Codex Desktop 只弹出笼统的“plugin install failed”，请看
[docs/installation.md](docs/installation.md)。

## 按图像选择分析模式

### 常见分析模式

- `broken roots`
  - 适合洗净后铺开的断根、根段或散根扫描图
  - 更关注长度、直径、面积、体积和拓扑指标
- `whole root / crown`
  - 适合完整根系、根冠或 seedling crown 图像
  - 更关注整体结构、形态和可视化证据

如果高层 `measure` 命令没有暴露你需要的某个 RVE 参数，可以用：

```powershell
<plugin-root>\bin\root-measure.cmd raw -- <rv.exe arguments>
```

先用一张图核对比例尺和分割质量，再处理整批图像。示例里的路径、DPI 和每毫米像素数均需换成你的实际值。

#### 第一次分析自己的数据

可以直接对 Codex 说：

```text
用 Root Measure 分析 D:\data\scans，扫描精度是 600 DPI。
```

如果你不确定该怎么选模式或参数：

```text
启动 Root Measure 的引导式分析流程。
```

等价命令：

```powershell
<plugin-root>\bin\root-measure.cmd wizard
<plugin-root>\bin\root-measure.cmd measure --input D:\data\scans --dpi 600 --preset broken-roots
<plugin-root>\bin\root-measure.cmd measure --input D:\data\roots --pixels-per-mm 13.27 --preset whole-root
```

## 输出内容

每次高层分析都会生成一个结果目录。默认情况下，结果会写到输入路径旁边的：

```text
root-measure-results\root-measure-<timestamp>
```

常见产物包括：

- `features.csv`：测量结果表
- `viewer.html`：本地结果查看页
- `viewer-data.json`：viewer 使用的数据
- `run_manifest.json`：输入、参数、工具 hash 和产物记录
- `rv.stdout.txt`、`rv.stderr.txt`、`rv.log`：运行日志
- segmentation 与 feature overlay 图像

常用命令：

```powershell
<plugin-root>\bin\root-measure.cmd runs --path D:\data\scans --limit 10
<plugin-root>\bin\root-measure.cmd inspect --run <run-folder>
<plugin-root>\bin\root-measure.cmd doctor
```

### 能测什么

Root Measure 读取 RVE 输出并生成 `features.csv`。常见指标包括：

- 根长、表面积、投影面积、体积
- 根尖数、分枝点数、分枝频率
- 平均直径、中位直径、最大直径
- 按直径范围分箱的长度、面积、表面积和体积
- 运行诊断信息，例如文件名、ROI 和计算耗时

注意：`Computation.Time.s` 是运行时间，不是生物学性状。只有在
`DPI` 或 `pixels/mm` 正确时，`mm`、`mm2`、`mm3` 才能按真实物理单位解释。

## 测量边界

先用原始扫描的标定值核对单位。没有预期表或历史基准时，检查图像数、轮廓图、结果行数和运行参数。只有手头有可比的参考结果时才能进行数值复现对比。

## 复现与进阶使用

### 公开数据复现

只有在你手头已经有 `expected CSV` 或历史 baseline 时，才进入复现对比流程。

```powershell
<plugin-root>\bin\root-measure.cmd compare --actual <features.csv> --expected <expected.csv> --key File.Name
```

如果 expected 表里 `File.Name` 有重复：

```powershell
<plugin-root>\bin\root-measure.cmd compare --actual <features.csv> --expected <expected.csv> --key File.Name --duplicate-key-mode BestMatch
```

GitHub `imageexamples` 更适合 smoke test，不应直接当作官方数值标准答案。

更多说明见 [docs/reproducibility.md](docs/reproducibility.md)。

### 文档

- [docs/installation.md](docs/installation.md)：安装与常见安装坑
- [docs/usage.md](docs/usage.md)：日常分析流程
- [docs/reproducibility.md](docs/reproducibility.md)：公开数据复现与对比
- [docs/reproducibility-gotchas.md](docs/reproducibility-gotchas.md)：详细验证踩坑记录

### 教程站点

更完整的 GitHub Pages 教程、参数说明与复现记录见：

- [https://rimagination.github.io/root-measure/](https://rimagination.github.io/root-measure/)

### 这是什么

`root-measure` 适合这样的请求：

```text
用 Root Measure 分析这个根系图像文件夹，扫描精度是 600 DPI。
```

它保留 RhizoVision Explorer 的科学测量核心，同时补上更适合 Codex
工作流的外层能力：

- 用统一 CLI 提供稳定入口
- 用 `doctor` 和 `release-check` 做安装与发布校验
- 用 `viewer.html`、`run_manifest.json`、日志和中间图像保留证据链
- 用 `raw --` 保留完整 `rv.exe` 参数透传能力

## 参考资料

- RhizoVision Explorer: [https://www.rhizovision.com/](https://www.rhizovision.com/)
- RhizoVision Explorer GitHub:
  [https://github.com/predictivephenomics/RhizoVisionExplorer](https://github.com/predictivephenomics/RhizoVisionExplorer)
- Seethepalli, A. et al. (2021). RhizoVision Explorer: open-source software for
  root image analysis and measurement standardization. AoB PLANTS, 13(6), plab056.
  [https://doi.org/10.1093/aobpla/plab056](https://doi.org/10.1093/aobpla/plab056)
- RhizoVision Explorer Zenodo release:
  [https://doi.org/10.5281/zenodo.3747697](https://doi.org/10.5281/zenodo.3747697)

<a id="english"></a>

[Read in English →](./README.en.md)

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Froot-measure&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Froot-measure&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Froot-measure&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/root-measure">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Froot-measure&type=date&legend=top-left)
