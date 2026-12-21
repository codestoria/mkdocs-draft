# Markdown 代码块缩进异常排查与修复教程

在维护技术文档或 MkDocs / 静态站点（如 `learncpp-zh`）时，偶尔会出现“源码看起来整齐，但网页渲染后代码块缩进不是 4 个空格”的情况。本文以 `5.4-the-as-if-rule-and-compile-time-optimization.md` 的排查过程为例，说明问题成因、验证方法与修复步骤。

## 一、现象描述

在文档渲染后的页面中，部分 C++ 代码块会出现以下表现：

- 函数体缩进与预期 4 空格不一致（偏宽或偏窄）。
- 同一篇文章里，不同代码块缩进风格不统一。
- 终端查看时看似正常，但浏览器渲染或复制粘贴后出现空白差异。

## 二、原因分析

这类问题通常由**源文件空白字符混用**与**渲染层样式规则**共同导致：

1. **硬 Tab（`\t`）与空格混用**
   - 文档中部分代码块使用 `\t` 作为缩进，另一部分使用 4 个空格（`    `）。
   - 终端在显示 `grep` 或 `cat` 输出时，常会把 `\t` 视觉展开成对齐空格，掩盖了字节层面的差异。
2. **渲染器与主题的 `tab-size` 差异**
   - 浏览器、MkDocs 主题或语法高亮器（如 Pygments、Highlight.js、Prism）对 `pre` / `code` 的 `tab-size` 默认值可能不同（常见为 `4` 或 `8`）。
3. **主题样式或后处理干扰**
   - 若样式表覆写了 `padding`、`margin`、`text-indent`，或高亮器将前导空白拆分为独立节点，也会放大视觉上的缩进偏差。

## 三、排查与复现步骤

### 1. 检查文件中是否残留硬 Tab

在目标 Markdown 文件所在目录执行：

```bash
grep -n $'\t' 5.4-the-as-if-rule-and-compile-time-optimization.md
```

如果输出集中在围栏代码块（`` ```cpp ``）内部，说明源码层面确实存在制表符缩进。

### 2. 对比全文缩进规范

结合 `git diff` 或编辑器显示空白字符（Show Whitespace）功能，确认：

- 围栏代码块内部是否统一为 4 空格。
- 是否有非预期的多余空行或行尾空白。

## 四、解决方案

### 方案 A：将源文件内的 `\t` 统一替换为 4 个空格

使用 Python 脚本进行精确替换（避免依赖不同平台 `expand` 参数差异）：

```bash
python3 -c '
from pathlib import Path
p = Path("5.4-the-as-if-rule-and-compile-time-optimization.md")
p.write_text(p.read_text(encoding="utf-8").replace("\t", "    "), encoding="utf-8")
'
```

替换后再次检查：

```bash
grep -n $'\t' 5.4-the-as-if-rule-and-compile-time-optimization.md || echo "clean"
```

### 方案 B：在站点 CSS 中显式声明 `tab-size`

在 MkDocs 或自定义样式表中补充：

```css
pre,
code {
    tab-size: 4;
    -moz-tab-size: 4;
}
```

这样可以降低外部编辑器或历史提交中残留 `\t` 带来的渲染波动。

### 方案 C：建立仓库级防回归约束

- 在仓库根目录维护 `.editorconfig`，明确约定 Markdown 与 C++ 代码块的缩进策略。
- 在 CI 中加入制表符检查脚本，拦截新增代码块中的硬 Tab。

## 五、发布前验收清单

1. 运行 `grep -n $'\t' <file>` 确认无残留制表符。
2. 执行 `git diff` 核对仅修改了缩进空白，未误改代码逻辑或注释。
3. 重新构建站点并刷新页面，对照 `int main()` 的 `{` 与内部语句对齐效果。
