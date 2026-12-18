# 当前设计文档的可编辑 TeX 源

本目录为《安德鲁牙科系统设计文档》的当前可编辑源，采用中南大学 2026 届附件 6 课程论文 LaTeX 版式（`csu-format.sty`）：

- `main.tex`：主文档源码（含封面、中文摘要、英文摘要、格式一目录、第 1–10 章正文与 14 篇 GB/T 7714 参考文献）。
- `csu-format.sty`：中南大学附件 6 排版格式宏包（A4 上下 2.5cm/左 3.0cm/右 2.0cm、macOS 原生 TrueType `CIDFontType2` 宋体/黑体/楷体/Times New Roman/Menlo、页眉校标+题名、页脚“第 n 页　共 m 页”）。
- `figures/`、`media/` 与 `../../screenshots/`：编译所需的 44 幅去冗余标题黑白矢量 PDF 图形、校标图片及 5 幅线上系统实机运行截图（另 16 幅与现行表结构及流程完全同步的图形由原生 TikZ 在 `main.tex` 中绘制，合计 65 幅图）。

## 编译说明

在本目录运行三轮 XeLaTeX，使目录、图号（`图 1-1`）、表号（`表 1-1`）、公式编号及末页总页数标签 `csu:last-body-page` 完全稳定：

```bash
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```
