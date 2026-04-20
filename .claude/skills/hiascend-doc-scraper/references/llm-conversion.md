# HTML转Markdown转换规则

## 转换要求

将HTML内容转换为干净的Markdown格式。

## 转换规则

1. **标题层级**：保持h1-h6的层级结构
2. **代码块**：使用 fenced code block，标明语言
3. **表格**：转换为Markdown表格格式
4. **列表**：转换为正确的Markdown列表格式
5. **链接**：保留原始href
6. **图片**：转换为Markdown图片格式

## 排除内容

- 导航栏
- 搜索框
- 版本选择器
- 面包屑
- 上一篇/下一篇链接
- 分页控件
- Footer
- 任何UI元素

## 输出格式

直接输出转换后的Markdown内容，不包含frontmatter。
