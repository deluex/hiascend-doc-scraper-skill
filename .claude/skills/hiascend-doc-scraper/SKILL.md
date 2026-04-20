---
name: hiascend-doc-scraper
description: 从hiascend.com抓取文档并转换为Markdown格式
allowed-tools: Bash(playwright-cli:*) Bash(mkdir:*) Bash(rm:*)
---

# 昇腾文档抓取工具

从 https://developer.hiascend.com/ 抓取文档并转换为Markdown文件。

## 前置要求

**使用前必须先阅读并理解 `playwright-cli` skill**

所有网络和页面操作必须通过 `playwright-cli` 完成。

## 核心约束

1. **Playwright-cli执行**：所有网络和页面操作必须通过playwright-cli完成
2. **目录层级来自面包屑**：目录结构由面包屑导航决定，非URL路径
3. **1080p窗口**：导航前先将浏览器调整为1920x1080
4. **LLM转换**：HTML转Markdown由LLM完成，非JS脚本
5. **输出路径**：默认为项目根目录下的 `doc/hiascend`
6. **Version从下拉框获取**：从页面version下拉框获取，非URL
7. **极简frontmatter**：仅包含 `url` 和 `scraped_date`
8. **路径加引号**：创建目录时使用引号防止空格问题

## 递归解析流程

### 第1步：确定目录/文件名

进入页面后，首先确定目录名或文件名：
- **侧边栏最上方的非搜索框的加粗文本**

### 第2步：确定父目录

根据右上方的版本下拉框确定版本。

根据打开的第一篇文章的面包屑确定父目录：
- 查找面包屑路径中哪一级包含了第1步确定的目录名
- 目录名之前的路径即为父目录
- 确定父目录存在，如果不存在则创建父目录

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

# 获取版本
playwright-cli eval "document.querySelector('select')?.value"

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

将HTML内容发送给LLM进行Markdown转换，详见 `references/llm-conversion.md`
