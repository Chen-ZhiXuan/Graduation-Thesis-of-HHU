# hhu-thesis-bachelor

河海大学本科毕业论文 LaTeX 模板（理工科），基于 [hhuthesis](https://github.com/caowenhan/hhuthesis) 项目改编。

## 简介

本模板专为河海大学本科毕业论文设计，在 [hhuthesis](https://github.com/caowenhan/hhuthesis) 的基础上进行了格式调整，适用于本科论文的封面、目录、声明页等格式要求。

中英文封面、目录等已预设好格式，使用者只需专注于论文内容写作即可。

## 重要提醒

**本模板并非官方模板，不保证格式完全符合学校的格式要求。**

毕业论文规范可能每年变化，请使用者以当年学校公布的论文规范为标准。如老师对格式有特殊要求，可在 `hhu-thesis-bachelor.cls` 中自行修改。

## 环境要求

- XeLaTeX（推荐使用 [TeX Live 2026](https://www.tug.org/texlive/)）

## 快速开始

1. 编辑 [hhuthesis-example.tex](hhuthesis-example.tex) 填写论文元信息（学号、标题、姓名、导师等）
2. 在 [chapters/](chapters/) 文件夹中撰写各章节内容
3. 在 [reference/](reference/) 文件夹中添加参考文献（BibTeX `.bib` 格式）
4. 编译生成 PDF：

```bash
latexmk hhuthesis-example
```

## 项目结构

```
├── hhu-thesis-bachelor.cls   # 核心类文件，定义论文格式
├── hhuthesis-example.tex      # 主文件，填写元信息并引入各章节
├── hhuthesis-numeric.bst      # 参考文献样式
├── hhuname.png                # 封面需要的校徽图片
├── latexmkrc                  # 构建配置
├── chapters/                  # 论文章节（按 .tex 文件分章）
├── reference/                 # 参考文献 .bib 文件
└── figures/                   # 论文插图
```

## 自定义样式

如需修改格式（字体、行距、页边距等），直接编辑 `hhu-thesis-bachelor.cls` 文件即可。

## 问题反馈

如遇到问题请通过 [GitHub Issues](https://github.com/Chen-ZhiXuan/Graduation-Thesis-of-HHU/issues) 提交。
