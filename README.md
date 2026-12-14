# 哈尔滨工业大学期刊投稿信模板

面向哈尔滨工业大学作者的英文期刊投稿信（cover letter）模板。模板为 A4 单页，包含稿件信息、研究问题与期刊契合度、主要贡献、通讯作者信息和投稿声明。

## 下载

| 文件 | 用途 |
| --- | --- |
| [Cover_Letter_Template.docx](Cover_Letter_Template.docx) | 用 Word 编辑 |
| [Cover_Letter_Template.tex](Cover_Letter_Template.tex) | 用 LaTeX 编辑 |
| [Cover_Letter_Template.pdf](Cover_Letter_Template.pdf) | 查看排版示例 |
| [HIT_Logo.pdf](HIT_Logo.pdf) | LaTeX 版使用的校标文件，与 TeX 源文件放在同一目录 |

## 怎样填写

替换时请连同方括号一起替换。题目出现在信头和投稿首句，期刊名出现在信头、投稿首句、研究概述、致谢和声明中。

- **Word**　用 `Ctrl + H` 打开“查找和替换”，关闭“使用通配符”。从文档中复制 `[Manuscript title]`、`[Journal name]` 和 `[Corresponding author’s name]`，逐项选择“全部替换”。其余字段各填一次。
- **LaTeX**　只需填写文件开头的 17 个字段。保留命令和花括号，例如把 `\newcommand{\papertitle}{[Manuscript title]}` 改成 `\newcommand{\papertitle}{Short-Term Forecasting of Urban Water Demand}`。同一字段会在全文自动复用。

填写信头和落款时，按稿件顺序列出全部作者，并填写通讯作者姓名、院系或研究中心、邮箱、投稿日期和目标期刊全名。

### 正文填空示例

下面用一篇虚构的城市用水量预测论文演示填写方式。句号已写在模板里，填入的内容无需加句号。

| 占位符 | 填写内容 | 英文示例 |
| --- | --- | --- |
| `[research problem]` | 研究问题 | short-term water demand forecasting |
| `[research setting]` | 研究场景 | urban water distribution networks |
| `[proposed approach]` | 总体思路 | a forecasting approach that combines weather and meter data |
| `[specific benefit to readers]` | 接在 *enables them to* 后的动词短语 | plan pump schedules a day in advance |
| `[new method or framework]` | 方法或框架，包含必要的冠词 | a model that accounts for hourly changes in temperature |
| `[objective]` | 接在 *to* 后的动词短语 | predict peak water demand |
| `[main theoretical or empirical finding]` | 接在 *that* 后的完整分句 | the timing of peak demand varies with the daily temperature range |
| `[type of evidence]` | 分析方法或验证依据 | meter readings from three cities |
| `[key result]` | 接在 *that* 后的完整分句 | the model reduces the mean absolute error by 12% compared with a seasonal baseline |
| `[conditions of the study]` | 接在 *under* 后的适用条件 | hot weather conditions |

填写后，第一段和第一条贡献如下。

> We are pleased to submit our manuscript entitled “*Short-Term Forecasting of Urban Water Demand*” for consideration for publication in *Journal of Example Studies*.

> We develop a model that accounts for hourly changes in temperature to predict peak water demand.

按稿件内容增删贡献条目。投稿前搜索左方括号 `[`，检查是否还有遗漏，并逐项核实原创性、一稿多投及全体作者同意投稿等声明。

## 编译 LaTeX 版

将 `Cover_Letter_Template.tex` 和 `HIT_Logo.pdf` 放在同一目录，在该目录运行以下命令。使用 Overleaf 时，上传这两个文件并选择 pdfLaTeX 编译器。

```sh
pdflatex -interaction=nonstopmode -halt-on-error Cover_Letter_Template.tex
```

如果正文含有百分号、下划线或与号，请分别写成 `\%`、`\_` 和 `\&`。例如，表中的 `12%` 在 LaTeX 中写作 `12\%`。

## 校标来源

本模板由个人维护。校标取自哈尔滨工业大学视觉识别系统手册 A-3-01 彩色标准样式，使用时请遵循学校的相关规定。[哈尔滨工业大学视觉识别系统手册](https://zri.hit.edu.cn/_upload/article/files/98/51/0533957a4593ace7556731065e61/375a362f-fbc3-4fc2-ba9e-2a62ab40d890.pdf#page=11)
