# qPCR 快速分析 2.0

**粘贴一张原始 Ct 表，直接得到可写进论文的图。** 单文件、纯离线、零安装 —— 不需要 Python、R 或任何依赖，也不上传任何数据。

<p>
<a href="https://condathinker.github.io/qPCR_analysis/"><img alt="在线使用" src="https://img.shields.io/badge/在线使用-点开即用-2196F3?style=for-the-badge"></a>
<a href="https://github.com/condaThinker/qPCR_analysis/releases/latest"><img alt="下载离线版" src="https://img.shields.io/badge/下载-离线版-4CAF50?style=for-the-badge"></a>
</p>

<p>
<img alt="license" src="https://img.shields.io/github/license/condaThinker/qPCR_analysis">
<img alt="release" src="https://img.shields.io/github/v/release/condaThinker/qPCR_analysis">
<img alt="size" src="https://img.shields.io/badge/单文件-270%20KB-6c5ce7">
<img alt="offline" src="https://img.shields.io/badge/完全离线-无外部请求-orange">
</p>

---

## 立即使用

### 方式一：在线打开（推荐，点开即用）

直接访问 **[condathinker.github.io/qPCR_analysis](https://condathinker.github.io/qPCR_analysis/)**，建议按 `Ctrl + D` 收藏到书签栏 —— 以后点一次图标即可开始分析，无需下载、无需安装。

> 页面加载完成后即完全在本地浏览器中运行，计算过程不经过任何服务器。

### 方式二：下载离线版

**[直接下载 qPCR-QuickAnalysis-2.0.zip](https://github.com/condaThinker/qPCR_analysis/releases/latest/download/qPCR-QuickAnalysis-2.0.zip)**（约 77 KB）

解压后双击其中的 `qPCR快速分析_2.0.html`，用 Chrome / Edge / Firefox 打开即可。适合无网络环境、或希望把工具放在 U 盘里随身携带的场景。

> `releases/latest/download/...` 是固定链接，以后发布新版本会自动指向最新包，无需重新收藏。

### 方式三：克隆仓库

```bash
git clone https://github.com/condaThinker/qPCR_analysis.git
```

打开 `index.html` 即可，全部功能在该单文件内。

---

## 目录文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 完整主程序（纯单文件 HTML/CSS/JS，双击即可运行，所有预设与模板保存在浏览器 `localStorage`） |
| `README.md` | 本说明文档 |
| `CITATION.cff` | 引用元数据，GitHub 会据此生成 "Cite this repository" |
| `LICENSE` | MIT 许可证 |

---

## 核心功能一览

### 步骤 1：粘贴原始数据与智能列对齐

- 支持直接从 Excel、QuantStudio、CFX 等荧光定量 PCR 软件复制整表粘贴（自动兼容 Tab、逗号、分号及多空白分隔）。
- **自动过滤无效行**：自动跳过 `Undetermined`、`NA`、空值或非数值 Ct 行；支持常见原始导出格式（如 `Sample Name`、`Target Name`、`CT`/`Cq`）。
- **多基因独立分组兼容**：不同靶基因若对应不同实验组别（例如 `IL1B` 对应 `Ctrl-1~Ctrl-3`，而 `IL6` 对应 `T1-1~T1-3`），系统会按基因实际出现的样本自动隔离归组，互不串组。
- 内置 **「载入示例数据 (时间梯度示例)」**，点击即可一键体验全流程计算、统计与多基因作图。

---

### 步骤 2：双模式参数确认、Excel 公式导出与原表矫正

提供两种灵活的对照组与分组配置模式（顶部 `#paramGroupModeTabs` 一键切换）：

1. **经典对照模式**
   - 下拉多选框按样本在表格中的**首次出现顺序**展示全部样本，勾选 1 个或多个对照组样本作为 $\Delta\Delta C_t$ 计算基准。
2. **勾选建组模式（含出现顺序预设）**
   - 适合同一处理组在上机时被命名为 `ctrl-1` / `ctrl-2` / `ctrl-3` 或 `T-1` / `T-2` / `T-3` 等场景：
     - 左侧样本列表严格按原始表格**首次出现顺序（`#1, #2, #3...`）**排列，支持按住 `Shift` 连选、`全选未分组`、`清空勾选`。
     - 勾选多个样本后输入组名（如 `Ctrl`、`Treat`）并勾选 **「设为对照组」**，一键创建组别并同步写入对照组与步骤 4 分组映射。
     - **出现顺序预设**：支持将各组对应的出现序号与对照基准保存为预设（`localStorage` 持久化），并可开启 **「解析后自动勾选」**。后续导入同一块板子布局的其他指标 Excel 表时，即使不同次上机将样本写成 `c-1`、`C1`、`c1`、`Ctrl1` 等不同命名，也可按出现顺序自动完成勾选与分组。

#### 物种基因名一键格式化

- 支持在 **原样** / **人（全大写，如 `IL6`）** / **小鼠（首字母大写，如 `Il6`）** 之间一键切换，同步更新结果表、统计汇总表和全部图表标题。

#### 数据计算与多种复制导出

- **2. 执行计算**：按 $\Delta C_t = C_t(\text{目标基因}) - \overline{C_t}(\text{该样本内参})$、$\Delta\Delta C_t = \Delta C_t - \overline{\Delta C_t}(\text{对照组})$、$RQ = 2^{-\Delta\Delta C_t}$ 计算。
- **3. 复制结果 (按基因排序)**：
  - 默认勾选 **「携带 Excel 动态公式」**：复制到剪贴板并从 Excel `A1` 单元格粘贴后，`ΔCt`、`ΔΔCt`、`RQ` 列自带 `AVERAGEIFS` 与 `2^(-ΔΔCt)` 实时公式，在 Excel 中直接删除任意异常原始 `CT` 值即可自动重算整组均值与相对表达量。
  - 取消勾选时复制纯数值结果。
- **4. 复制矫正后的原表**：针对仪器导出时选错内参或对照组导致的错误列，按你在页面中指定的正确内参和对照组重新计算并回填 `Ct Mean`、`Ct SD`、`Delta Ct`、`Delta Ct Mean`、`Delta Ct SD`、`Delta Ct SE`、`Delta Delta Ct`、`RQ`、`RQ Min`、`RQ Max`（以及部分常见别名列），其余原始列与行序、列序保持完全不变，可直接粘贴回原 Excel 表格。

---

### 步骤 4：统计汇总（One-way ANOVA + Tukey-Kramer 汇总表）

- 支持通过 `样本名 => 组名` 合并生物学重复（勾选建组模式会自动填充此处），并通过前缀自动推算或手工映射 `组名 => 参考组名`。
- 生成含 `Mean`、`SD`、`SEM`、`N`、单因素方差分析 $p$ 值及 Tukey-Kramer 事后两两检验 $p$ 值的统计表，并自动生成可直接粘贴到论文 Methods 部分的统计学方法描述。

---

### 步骤 5：GraphPad 风格作图与批量导出

#### 1. 两级编辑作用域（全局同步 vs 单图精修）

- 默认处于 **「全部基因同步」** 模式：拖动/微调组别顺序、修改参考/对照组、勾选/取消显著性对比或使用快捷勾选按钮时，会同步应用到所有基因图。
- **单图精修**：点击右侧网格中的任意一张特定基因卡片（或卡片右上角「精修」），进入该基因的单独精修状态（显示 `精修中` 标记），之后的组别顺序、对照组与显著性修改仅对该基因生效；点击左侧「全部基因同步」即可切回全局模式。

#### 2. 技术重复孔作图切换（仅作图，不影响复制结果）

- 提供 **「单孔全部显示」** 与 **「重复孔取均值」** 两种作图模式切换（在步骤 2 切换到「勾选建组模式」时自动启用「重复孔取均值」）：
  - **重复孔取均值**：自动识别同一样本名对应的多个技术复孔（如 `ctrl-1` 测了 2~3 个复孔），在作图时先对当前指标（`RQ` / `ΔCt` / `log2(RQ)`）取样品内均值，再作为 1 个独立生物学样本点绘入柱状图并参与图上显著性检验。
  - **不影响复制结果**：步骤 3 结果表及「3. 复制结果」「4. 复制矫正后的原表」始终完整保留全部原始重复孔。

#### 3. X 轴组别展示、拖拽排序与多板方案模板

- **拖拽调序**：按住组别芯片的 `⋮⋮` 手柄可直接左右拖动调整 X 轴顺序（亦支持 `◀ ▶` 按钮及点色块单组改色）。
- **X 轴展示方式**：
  - **单行组别名**：支持直接编辑每个组别的显示名，支持横排（`0°`）或逆时针旋转（`-30°`、`-45°`、`-60°`、`-90°`）。
  - **+/- 与浓度矩阵**：可创建多行药物/处理因素，填写 `+` / `-` 或数值（含数值行自动在右侧显示浓度单位，默认 `μM`，可自由修改），支持从组名智能识别（`自动识别`）与增删药物行。
- **组别方案模板（跨板一键复用）**：可将当前设计好的 X 轴展示模式、组别名、`+/-` 浓度矩阵、组别顺序、对照及配色保存至 `localStorage`，解析同一组别设计的新板数据后点击 **「一键应用」** 即可全部恢复。

#### 4. 8 种 GraphPad 风格统计检验与显著性标注

- 内置 **One-way ANOVA + Tukey (Tukey-Kramer)**、**Dunnett**、**Holm-Šídák**、**Bonferroni**、**Unpaired Student's t-test**、**Welch's t-test**、**Kruskal-Wallis + Dunn's**、**Mann-Whitney U test**。
- 支持设置多重校正范围 $M$、显著性标注样式（星号 / 星号+`ns` / `p` 值 / 星号+`p` 值）、扁平横线或带端脚括号，支持按 `全部组对`、`vs 对照组`、`仅显著` 筛选与快捷勾选。

#### 5. 出版级轴尺寸、38 套配色与一键多图导出

- **精确物理尺寸**：支持直接设定坐标轴区宽高（如 `5.0 × 4.0 cm` 及常用快捷尺寸），支持 Y 轴范围/步长、字体字号（pt）、散点半径、柱宽比例、扁平/端脚括号及 Y 轴标题左右微调偏移。
- **38 套科研配色方案**：均清晰去掉收藏数并标注精确色数（如 `[10色]`、`[15色]`、`[13色]`、`[12色]`），包含：
  - 默认与基础配色 4 套（`10色`/`8色`/`1色`）；
  - 10 色科研多组方案 4 套（AAAS/Science、JCO、Tableau 10、D3/Matplotlib）；
  - 15 色超多组方案 4 套（Paul Tol 定性、UCSCGB、D3/Plotly、柔和马卡龙）；
  - `color.amfe.space` Top 25 精选及 9 色多色补充（含全站最多色 13/12/11/9 色方案）。
- **单图与批量导出**：
  - 支持多基因卡片网格总览或单图放大精修预览；
  - 支持 150 / 300 / 600 DPI 高清 PNG 导出、SVG 矢量图导出、当前图一键写入剪贴板；
  - 支持 **「一键复制多张独立图片」**（多图 HTML 对象直接粘贴进 Word/WPS/PPT 成为独立图片对象）、**「逐张连拍复制到 PPT」** 排队逐张复制原生 PNG，以及 **「打包 PNG (.zip)」** / **「打包 SVG (.zip)」** 一键下载。

---

## 数据隐私

本工具为纯前端单文件应用：**不发送任何网络请求，不上传任何实验数据**。原始 Ct 表、计算结果与作图参数仅存在于当前浏览器内存与 `localStorage` 中。在离线版中可断网使用以进一步确认这一点。

`localStorage` 仅用于保存你主动创建的预设（出现顺序预设、组别方案模板、配色偏好）。更换浏览器或清除浏览器数据会丢失这些预设，建议用「保存为预设」后另行记录。

---

## 引用

若本工具对你的研究有帮助，欢迎在论文中引用（GitHub 仓库页右上角 "Cite this repository" 可直接生成引用格式）：

```
condaThinker. (2026). qPCR 快速分析 (qPCR Quick Analysis) (Version 2.0.1) [Computer software].
https://github.com/condaThinker/qPCR_analysis
```

## 贡献与反馈

使用中遇到解析失败、分组异常或统计结果与预期不符，请在 [Issues](https://github.com/condaThinker/qPCR_analysis/issues) 提交，并附上脱敏后的原始表片段（**请勿上传未发表的完整实验数据**）。

## 许可证

[MIT](LICENSE) © 2026 condaThinker

## 免责声明

本工具按"现状"提供，作者不对计算结果的正确性作任何明示或暗示的担保。统计检验实现遵循通用公式，但**发表前请自行核对关键数值**，并以 GraphPad Prism / R 等成熟软件交叉验证。因使用本工具导致的任何学术或商业后果，作者不承担责任。
