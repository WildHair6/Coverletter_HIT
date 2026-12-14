# 哈尔滨工业大学期刊投稿信模板

面向哈尔滨工业大学作者的英文期刊投稿信（cover letter）模板。模板为 A4 单页，包含稿件信息、研究问题与期刊契合度、主要贡献、通讯作者信息和投稿声明。

## 下载

| 文件 | 用途 |
| --- | --- |
| [Cover_Letter_Template.docx](Cover_Letter_Template.docx) | 用 Word 编辑 |
| [Cover_Letter_Template.tex](Cover_Letter_Template.tex) | 用 LaTeX 编辑 |
| [Cover_Letter_Template.pdf](Cover_Letter_Template.pdf) | 查看排版示例 |
| [HIT_Logo.pdf](HIT_Logo.pdf) | LaTeX 版使用的校标文件，与 TeX 源文件放在同一目录 |

## 使用方法

1. 替换稿件题目、作者名单、目标期刊、投稿日期和通讯作者信息。
2. 用简短的正文说明研究问题、与期刊范围的关系和主要贡献。根据稿件实际内容调整贡献的条数。
3. 按目标期刊的要求和稿件的实际情况核对投稿声明，导出 PDF。

Word 版可直接编辑方括号内的占位内容。LaTeX 版的稿件信息集中在导言区，正文和声明可在文档主体中修改。将 `Cover_Letter_Template.tex` 和 `HIT_Logo.pdf` 放在同一目录，使用 TeX Live 或 MiKTeX 运行以下命令。在 Overleaf 中上传这两个文件，并选择 pdfLaTeX 编译器。

```sh
pdflatex -interaction=nonstopmode -halt-on-error Cover_Letter_Template.tex
```

## 校标来源

本模板由个人维护。校标取自哈尔滨工业大学视觉识别系统手册 A-3-01 彩色标准样式，使用时请遵循学校的相关规定。[哈尔滨工业大学视觉识别系统手册](https://zri.hit.edu.cn/_upload/article/files/98/51/0533957a4593ace7556731065e61/375a362f-fbc3-4fc2-ba9e-2a62ab40d890.pdf#page=11)
