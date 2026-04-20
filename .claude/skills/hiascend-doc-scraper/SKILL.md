---
name: hiascend-doc-scraper
description: 从hiascend.com抓取文档并转换为Markdown格式
allowed-tools: Bash(playwright-cli:*) Bash(mkdir:*) Bash(rm:*)
---

# 昇腾文档抓取工具

从 https://developer.hiascend.com/ 抓取文档并转换为Markdown文件。

## 前置要求

**使用前必须先阅读并理解 `playwright-cli` skill**，所有网络和页面操作必须通过 `playwright-cli` 完成。

## 核心约束

1. **目录层级**：目录结构由算法推测决定，非URL路径
2. **1080p窗口**：导航前先将浏览器调整为1920x1080
3. **输出路径**：`doc/hiascend/{product}/{version}/.../{子项}`
   - product：右上方版本下拉框旁边的产品名称
   - version：右上方的版本下拉框值
   - 子项路径：根据面包屑和导航栏解析

## 递归解析流程

### 第1步：确定目录/文件名

进入页面后，首先确定目录名或文件名：
- **侧边栏最上方的非搜索框的加粗文本**

### 第2步：确定父目录

根据右上方的产品名称确定product。根据右上方的版本下拉框确定版本（可能不存在）。

根据打开的第一篇文章的面包屑确定父目录：
- 查找面包屑路径中哪一级包含了第1步确定的目录名
- 目录名之前的路径即为父目录，注意需要放在对应版本下
- 确定父目录存在，如果不存在则创建父目录。**创建目录时使用引号防止空格问题**

输出基础路径：`doc/hiascend/{product}/{version}/...`

### 第3步：判断页面类型并创建内容

| 页面类型 | 判断条件 | 处理方式 |
|---------|---------|---------|
| 简单页面 | 侧边栏仅有一项且仅一篇文章 | 按第4步解析为唯一md，放置到第2步确定的父目录下，返回 |
| 复杂页面 | 侧边栏有多个可展开项 | 在第2步确定的父目录下创建目录 |

### 第4步：遍历侧边栏

依次遍历侧边栏所有项：

| 侧边栏项类型 | 处理方式 |
|------------|---------|
| 非跳转的非叶子节点 | 创建子目录 |
| 非跳转的叶子节点 | 在上级目录创建文件 |
| 跳转的叶子节点 | 递归从第1步开始处理 |

**注意**：
- 优先采用广度优先搜索，即先处理非跳转节点，最后再递归深入处理跳转节点。
- 是否递归深入**跳转的叶子节点**由用户需求决定，根据标题相关性选择是否深入子节点，如果不相关则跳过。
- 由于文档树可能出现环形引用，因此如果判断输出目录下，当前页面对应的目录所有直接子节点与页面的侧边栏的内容相符，可以智能跳过，除非明确指示更新或有搜索诉求。
- 可以根据用户需求提前结束抓取。

## 关键概念

1. **目录名来源**：侧边栏最上方非搜索框的加粗文本
2. **父目录确定**：通过第一篇文章的面包屑查找目录名所在层级
3. **简单页面**：直接输出md到父目录，完成后返回
4. **复杂页面**：创建目录，继续遍历子节点
5. **跳转节点**：触发递归，重新从第1步开始

## 文件格式

```markdown
---
url: https://developer.hiascend.com/document/...
scraped_date: 2026-04-20
---

# 文章标题

正文内容...
```

## Playwright命令示例

```bash
# 获取面包屑
playwright-cli eval "document.querySelector('.breadcrumb')?.textContent"

# 获取版本（右上角下拉框）
playwright-cli eval "document.querySelector('select')?.value"

# 获取产品名称（版本下拉框旁边）
playwright-cli eval "document.querySelector('.product-name, [class*=\"product\"]')?.textContent"

# 获取文章内容
playwright-cli eval "document.querySelector('article')?.innerHTML"

# 获取当前URL
playwright-cli eval "window.location.href"

# 判断是否跳转（点击前后URL对比）
playwright-cli eval "window.location.href"
playwright-cli click e15
playwright-cli eval "window.location.href"

# Tab处理
playwright-cli tab-list
playwright-cli tab-select 1
playwright-cli tab-close 1
playwright-cli tab-select 0
```

## LLM转换

将HTML内容转换为干净的Markdown格式，HTML转Markdown由LLM分析完成，避免使用非JS脚本。

### 转换规则

1. **标题层级**：保持h1-h6的层级结构
2. **代码块**：使用 fenced code block，标明语言
3. **表格**：转换为Markdown表格格式
4. **列表**：转换为正确的Markdown列表格式
5. **链接**：保留原始href
6. **图片**：转换为Markdown图片格式
7. **frontmatter**：Markdown包含 `url` 和 `scraped_date`

### 排除内容

- 导航栏
- 搜索框
- 版本选择器
- 面包屑
- 上一篇/下一篇链接
- 分页控件
- 注脚区域内容
- 任何UI元素
- 版权所有
