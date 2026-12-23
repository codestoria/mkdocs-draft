<div align="center">
  <img src="assets/learncpp-cover.svg" alt="LearnCpp 中文教程：从基础语法到现代 C++" width="100%">
  <br><br>
  <a href="https://codestoria.github.io/learn-cpp/"><strong>打开在线教程</strong></a>
  <br><br>
  <a href="https://github.com/codestoria/learn-cpp/actions/workflows/deploy.yml"><img src="https://github.com/codestoria/learn-cpp/actions/workflows/deploy.yml/badge.svg" alt="Deploy documentation"></a>
  <img src="https://img.shields.io/github/stars/codestoria/learn-cpp?style=flat-square" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/codestoria/learn-cpp?style=flat-square" alt="Last commit">
  <img src="https://img.shields.io/badge/C%2B%2B-学习资料-00599C?style=flat-square&logo=c%2B%2B" alt="C++ learning materials">
</div>

# LearnCpp 中文教程

**一份按学习路径整理的 C++ 中文资料。** 从开发环境、基本语法开始，逐步学习类型、函数、类、标准库与现代 C++ 特性。

课程内容以 [LearnCpp](https://www.learncpp.com/) 为主要来源：部分课程直接翻译原文，部分课程则综合参考相关原文后进行归纳、改写和补充。这里的中文表达与术语整理面向中文读者，建议结合 [LearnCpp 英文原文](https://www.learncpp.com/) 对照阅读。本项目由社区独立维护，并非 LearnCpp 官方中文版本。

网站由 [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) 构建。目录覆盖 35 个章节与附录、356 个课程条目；部分课程文件尚待补充正文。

## 开始学习

- **[阅读在线教程](https://codestoria.github.io/learn-cpp/)**：浏览按章节组织的课程目录。
- **[从第 0 章开始](https://codestoria.github.io/learn-cpp/00-introduction-getting-started/0.1-introduction-to-these-tutorials/)**：了解教程与 C++ 开发流程。
- **[查看全部章节](learncpp-zh/index.md)**：在仓库中直接阅读 Markdown 源文件。

## 内容来源与整理方式

本仓库不是逐篇完全一致的官方译本。课程编排和核心讲解主要依据 LearnCpp 原文，具体内容可能是直接翻译，也可能是从相关课程中综合整理后再翻译和改写；章节中的说明、术语和示例也会随中文整理而调整。原文请参阅 [LearnCpp](https://www.learncpp.com/)。

## 课程内容

| 学习阶段 | 主题 |
| --- | --- |
| 入门 | 开发环境、程序结构、变量、基本类型与控制流 |
| 语言基础 | 函数、作用域、类型转换、运算符、引用与指针 |
| 类型与标准库 | 枚举、结构体、类、数组、字符串、容器与算法 |
| 进阶 C++ | 模板、移动语义、智能指针、继承、多态、异常与输入输出 |
| 附录 | C++ 标准更新、补充专题及旧版文章 |

## 在本地预览

需要 Python 3.12 和 [uv](https://docs.astral.sh/uv/)：

```bash
git clone https://github.com/codestoria/learn-cpp.git
cd learn-cpp
uv sync --locked
uv run --locked mkdocs serve
```

浏览器打开终端显示的本地地址即可。修改 `learncpp-zh/` 下的 Markdown 后，页面会自动刷新。

生成静态站点：

```bash
uv run --locked mkdocs build --strict
```

## 项目结构

```text
learn-cpp/
├── assets/                 # 仓库首页封面等资源
├── learncpp-zh/
│   ├── index.md            # MkDocs 首页与总课程导航
│   ├── 00-.../index.md     # 各章目录
│   └── ...                 # 课程 Markdown
├── mkdocs.yml
└── pyproject.toml
```

## 参与整理

欢迎通过 Issue 或 Pull Request 反馈错字、术语、链接和内容问题。新增或调整课程时，请保留现有 MkDocs Markdown 格式，并确保章节索引能找到对应课程。
