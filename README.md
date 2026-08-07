# 本地 LaTeX 排版工作站 · 完整使用手册

> 从零搭建「完全离线的 LaTeX 排版工作站」，把 `.tex` 代码变成漂亮的 PDF，
> 以及把 `.tex` 源文件转成公式可编辑的 Word 文档。
>
> 记录时间：2026-08-08 · 环境：Windows 11 · 由 Claude 协助搭建

---

## 目录

- [一、整体概念](#一整体概念)
- [二、部署本地 LaTeX 引擎（一次性安装）](#二部署本地-latex-引擎一次性安装)
- [三、安装 VS Code + LaTeX Workshop](#三安装-vs-code--latex-workshop)
- [四、创建 .tex 文件](#四创建-tex-文件)
- [五、编译成 PDF（两种方式）](#五编译成-pdf两种方式)
- [六、快捷键速查表](#六快捷键速查表)
- [七、PDF 保存在哪里](#七pdf-保存在哪里)
- [八、.tex 源文件转成 Word（公式可编辑）](#八tex-源文件转成-word公式可编辑)
- [九、⚠️ 千万别删的东西](#九千万别删的东西)
- [十、常见问题 FAQ](#十常见问题-faq)

---

## 一、整体概念

把一张图放在脑子里，整个系统就是这三样东西配合工作：

| 部件 | 是什么 | 类比 |
|---|---|---|
| **TeX Live 2026** | LaTeX 编译引擎（约 6~7 GB，"4980 个包"） | 打印机 |
| **VS Code + LaTeX Workshop** | 编辑器 + 自动编译插件 | 操作台 |
| **pandoc** | 把 `.tex` 源文件转成 Word 的工具 | 翻译机 |

工作流程一句话：

```
其他 AI 生成 .tex 代码
      ↓
用 VS Code 打开 .tex 文件
      ↓
Ctrl+S 保存（自动编译）→ Ctrl+Alt+V 预览 PDF
      ↓
（可选）pandoc 把 .tex 转成公式可编辑的 Word
```

---

## 二、部署本地 LaTeX 引擎（一次性安装）

### 2.1 下载 TeX Live 2026（那"4980 个东西"）

- 从国内镜像下载完整 ISO（约 6.78 GB）：推荐 **清华 TUNA / 中科大 USTC** 镜像
- 下载地址（安装时选择离你最近的镜像）：
  - 清华：`https://mirrors.tuna.tsinghua.edu.cn/CTAN/systems/texlive/Images/`
  - 中科大：`https://mirrors.ustc.edu.cn/CTAN/systems/texlive/Images/`
- 下载后双击 ISO 或用虚拟光驱挂载，运行 `install-tl-windows.bat`

### 2.2 安装要点

- **安装目录**：`C:\texlive\2026`（装在 C 盘，别放桌面/网盘）
- 全量安装：约 **4980 个包**，会滚动很久，**耐心等完**（约 20~60 分钟）
- 安装完成后会自动写入系统 PATH：
  `C:\texlive\2026\bin\windows`
- 验证是否成功（打开任意终端）：

```bash
xelatex --version
```

应看到类似 `XeTeX 3.141592653-2.6-0.999998 (TeX Live 2026)`。

### 2.3 中文学排版需要 XeLaTeX

中文文档必须用 **XeLaTeX** 编译（不是 LaTeX/pdfLaTeX），配合 `ctexart` 文类。

---

## 三、安装 VS Code + LaTeX Workshop

### 3.1 安装 VS Code

去官网下载安装：`https://code.visualstudio.com`

### 3.2 安装 LaTeX Workshop 扩展

1. 打开 VS Code
2. 左侧工具栏点「扩展」图标（或按 `Ctrl+Shift+X`）
3. 搜索 `LaTeX Workshop`
4. 点「安装」

### 3.3 注入 XeLaTeX 配置

按 `Ctrl+Shift+P` 打开命令面板 → 输入 `settings` → 选「首选项：打开用户设置(JSON)」。

把下面内容合并进 `settings.json`（保留原有的其他设置）：

```json
{
  "latex-workshop.latex.tools": [
    {
      "name": "xelatex",
      "command": "xelatex",
      "args": [
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "%DOC%"
      ]
    }
  ],
  "latex-workshop.latex.recipes": [
    {
      "name": "xelatex -> 极速编译",
      "tools": ["xelatex"]
    },
    {
      "name": "xelatex -> bibtex -> xelatex*2 (复杂交叉引用)",
      "tools": ["xelatex", "bibtex", "xelatex", "xelatex"]
    }
  ],
  "latex-workshop.latex.clean.fileTypes": [
    "*.aux", "*.bbl", "*.blg", "*.idx", "*.ind", "*.lof", "*.lot",
    "*.out", "*.toc", "*.acn", "*.acr", "*.alg", "*.glg", "*.glo",
    "*.gls", "*.ist", "*.fls", "*.log", "*.fdb_latexmk", "*.gz"
  ],
  "latex-workshop.latex.autoBuild.run": "onFileChange",
  "latex-workshop.view.pdf.viewer": "tab"
}
```

**说明**：
- `-file-line-error`：报错时显示 `文件:行号:` 格式，方便定位错误
- `autoBuild.run: onFileChange`：**保存即自动编译**
- `view.pdf.viewer: tab`：PDF 在 VS Code 内部标签页预览

### 3.4 验证安装

新建一个 `.tex` 文件（见下一节），保存看是否自动编译出 PDF。

---

## 四、创建 .tex 文件

### 4.1 最简单的方式

1. 在桌面/文件夹里**新建一个文件夹**（比如 `排版`）
2. 在文件夹里新建一个文本文件，改名为 `test.tex`
   （注意扩展名必须是 `.tex`，不是 `.txt`）
3. 右键 → **打开方式 → VS Code**

> 也可以直接打开 VS Code → 文件 → 新建文件 → `Ctrl+S` 另存为 `test.tex`。

### 4.2 最简可运行模板

```latex
\documentclass[UTF8, 12pt]{ctexart}
\usepackage{amsmath, amssymb}

\begin{document}
你好，世界！

数学公式：$f(x) = \frac{\ln x}{x}$

\end{document}
```

### 4.3 常用中文文档模板（含框、图形、表格）

```latex
\documentclass[UTF8, 12pt]{ctexart}
\usepackage{amsmath, amssymb}
\usepackage{geometry}
\geometry{a4paper, left=1.5cm, right=1.5cm, top=2cm, bottom=2cm}
\usepackage[most]{tcolorbox}
\usepackage{tikz}
\usepackage{eso-pic}
\usepackage{booktabs}

\definecolor{mainblue}{RGB}{43, 87, 154}

% 题目框
\newtcolorbox{problembox}{
    enhanced, colback=white, colframe=mainblue, boxrule=1.2pt, arc=3mm,
    attach boxed title to top left={xshift=5mm, yshift=-3mm},
    title={\sffamily\bfseries 【题目】},
    colbacktitle=mainblue, boxed title style={size=small, arc=2mm},
    left=3mm, right=3mm, top=4mm, bottom=2mm
}

\begin{document}
\begin{problembox}
求函数 $f(x) = \frac{\ln x}{x}$ 的单调区间与极值。
\end{problembox}

\begin{center}
\begin{tabular}{ccc}
\toprule
$x$ & $f(x)$ & 单调性 \\
\midrule
$(0, e)$ & 增 & 递增 \\
$(e, +\infty)$ & 减 & 递减 \\
\bottomrule
\end{tabular}
\end{center}

\end{document}
```

---

## 五、编译成 PDF（两种方式）

### 方式一：VS Code 自动编译（推荐）

1. 用 VS Code 打开 `.tex` 文件
2. **`Ctrl+S` 保存** → 自动触发编译（已在配置里设好 `onFileChange`）
3. **`Ctrl+Alt+V`** → 在 VS Code 内部预览 PDF

### 方式二：终端手动编译

打开终端（在 VS Code 内按 `Ctrl+~`），输入：

```bash
cd 你的文件夹路径
xelatex -interaction=nonstopmode -file-line-error 文件名.tex
```

**注意**：
- 第一次编译用于处理交叉引用，**建议跑两遍**（引用的编号/目录才会对）
- 遇到报错不要慌，看 `文件名:行号:` 提示定位

### 常见编译问题

| 现象 | 原因 | 解决 |
|---|---|---|
| 中文乱码或报错 | 用了 pdfLaTeX | 用 **XeLaTeX** 编译 |
| `nobreak` 报 pgfkeys 错误 | 参数名写错 | 改成 `unbreakable`（tcolorbox 正确键名） |
| `Illegal parameter number` | 宏里用了 `#9` 以上 | `\newcommand[8]` 最多到 `#8`，`#9+` 非法 |
| 表格太宽 Overfull | 列太挤 | 减小 `\tabcolsep`、用 `\footnotesize` |

---

## 六、快捷键速查表

| 快捷键 | 功能 |
|---|---|
| `Ctrl+S` | 保存文件（**自动触发编译**） |
| `Ctrl+Alt+V` | 预览 PDF（VS Code 内部标签页） |
| `Ctrl+Shift+P` | 命令面板（输入 "View LaTeX PDF" 也能预览） |
| `Ctrl+Shift+X` | 打开扩展面板 |
| `Ctrl+~` | 打开/关闭终端 |
| `Ctrl+Shift+E` | 打开资源管理器（看文件） |

> ⚠️ `Ctrl+Alt+V` 可能与某些输入法的快捷键冲突，冲突时用命令面板方式预览。

---

## 七、PDF 保存在哪里

- PDF 与 `.tex` **同名、同目录**生成
- 例如：`test.tex` 编译后 → 旁边的 `test.pdf`
- 所以建好文件夹管理：每个 `.tex` 放一个自己的文件夹，PDF 就在里面

---

## 八、.tex 源文件转成 Word（公式可编辑）

### 8.1 核心前提

> **有 `.tex` 源文件 → 公式完美还原；只有 PDF → 效果差。**

- `.tex` = 菜谱（公式写得清清楚楚）
- PDF = 做好的菜（只能靠猜）
- pandoc = 按菜谱重新做一份
- pdf2docx = 对着菜拍照再打印（细节糊）

### 8.2 安装 pandoc

1. 下载：`https://github.com/jgm/pandoc/releases`
   （Windows 选 `pandoc-x.y.z-windows-x86_64.zip`，约 40 MB）
   - GitHub 慢时用镜像：`https://gh-proxy.com/https://github.com/...`
2. 解压到任意文件夹（如 `翻译和排版\pandoc\`）
3. 找到 `pandoc.exe`

### 8.3 转换命令

在终端里：

```bash
cd 你的文件夹路径
"C:\...\pandoc.exe" 文件名.tex -o 文件名.docx --from latex --to docx
```

例如（本机路径）：

```bash
cd "C:\Users\ASUA\OneDrive\Desktop\ceshi"
"C:\Users\ASUA\OneDrive\Desktop\cc\翻译和排版\pandoc\pandoc-3.10.1\pandoc.exe" 导数.tex -o 导数.docx
```

### 8.4 转换效果

| 内容 | 效果 |
|---|---|
| 数学公式 | ✅ **298 个 Word 原生公式**，双击可编辑 |
| 分数/根号/上下标 | ✅ 完整保留（114 分数、5 根号、83 上标、89 下标）|
| 中文文字 | ✅ 完整保留 |
| 彩色解题框/水印 | ⚠️ 不保留（变成普通段落）|

**局限性**：
- 排版样式（彩色框、图形框、水印）不保留，变朴素文档
- TikZ 画的图不会转成 Word 图形
- 所以：**公式要完美 → pandoc；外观要华丽 → 直接交付 PDF**

### 8.5 替代工具 pdf2docx（效果较差）

之前项目用过 pdf2docx（Python 库），它从 PDF 直接转 Word：
- 公式 → 乱码文字（上下标全糊）
- 矢量函数图 → 丢失（只剩微小占位）
- 仅适合**纯文字、无公式**的 PDF

> ⚠️ 教训：**别再拿 pdf2docx 转数学文档**。有源文件就用 pandoc。

---

## 九、⚠️ 千万别删的东西

| 路径 | 是什么 | 删除后果 |
|---|---|---|
| `C:\texlive\2026` | LaTeX 引擎（约 6~7 GB，"4980 个包"） | 再也无法编译 PDF |
| Python 的 `site-packages` | 装了 pdf2docx 等工具 | 相关工具失效 |
| 翻译和排版\pandoc\ | pandoc 工具 | 无法转 Word |

**注意**：
- 引擎必须装在 C 盘，**不要**搬到 OneDrive/桌面文件夹（会导致云同步灾难）
- 桌面上那些 `.tex`/`.pdf` 文档文件夹可以随意删，**删了不影响排版能力**

---

## 十、常见问题 FAQ

**Q1：为什么一定要 XeLaTeX？**
中文文档需要 XeLaTeX（配合 ctexart 文类），LaTeX/pdfLaTeX 处理中文会乱码。

**Q2：编译报错，红字一大片？**
看 `文件名:行号:` 定位，通常是最上面第一个错误导致的连锁反应，修好第一个再编译。

**Q3：PDF 里的公式想改，怎么改？**
有 `.tex` 源文件就改源文件重新编译；如果是 pandoc 转出的 Word，公式双击即可编辑。

**Q4：朋友想要我这份文档，怎么分享？**
直接把这个仓库（Latex）发给他们，里面有这份完整手册。

---

## 附录 · 本次搭建实际记录

- TeX Live 2026 安装于 `C:\texlive\2026`，共 4980 包，验证 `xelatex --version` ✅
- LaTeX Workshop v10.17.1，XeLaTeX 配置注入 `settings.json` ✅
- 测试文件：`ultimate_test.tex`（3 页中文文档，含框/公式/表格/TikZ）✅
- 实战：`global100_finance.tex` 编译出 201 页 0 错误 0 Overfull 的 PDF ✅
- 实测：`导数.tex` 用 pandoc 转 Word，298 个原生公式全部可编辑 ✅
