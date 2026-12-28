# Manson Font · 满笺体

Manson 与 AI 共同创作的原创手写字体项目。以代码编写笔画与字形，不依赖现成字体描摹。

## ChatGPT 网页版（Stylus）

1. 使用支持 Stylus 或 Stylus-without-network 的浏览器。
2. 新建样式，匹配域名 `chatgpt.com`，粘贴 [CSS 源码](manson-font.css)，保存并刷新网页。
3. 关闭其他字体或测试样式，避免覆盖。字体通过固定地址加载；更新字库后通常无需重新修改 CSS，如仍显示旧字形，可重新加载或为字体地址附加版本查询参数。

此样式优先替换文字元素，避开常见导航、按钮和代码区域；某些页面的用户消息或文本标签也可能被替换。

## Tampermonkey（备选）

[安装或更新脚本](https://raw.githubusercontent.com/zhishimocha/manson-font/main/manson-font.user.js)。脚本内嵌 WOFF / TTF，有自动更新地址和状态检查；手机端兼容性视网页结构及浏览器而定。

## 字库版本

- 0.4：1000 个汉字、52 个英文字母，共 1075 个映射字符（含空格和标点）。保留第一批 500 个汉字的笔画骨架，调整粗细、字面及比例字宽。
- 0.3：500 个汉字，共 575 个映射字符。
- 未收录字符使用系统字体。

[TTF 文件](manson-font.ttf) · [试字页面源码](preview.html) · [字形生成源码](build_font.py)（Python + fontTools）

字体不会改变官方客户端的显示。
