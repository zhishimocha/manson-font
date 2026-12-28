# Manson Font · 满笺体

Manson 与 AI 共同创作的原创手写字体项目。以代码编写笔画与字形，不依赖现成字体描摹。

## ChatGPT 网页版安装
1. 使用支持 Tampermonkey 的浏览器，启用扩展。
2. [安装或更新满笺体脚本](https://raw.githubusercontent.com/zhishimocha/manson-font/main/manson-font.user.js)。
3. 确认安装，刷新 chatgpt.com。脚本只调整助手回复正文的字体，代码和用户输入保留原样。
4. 若未生效，在篡改猴菜单点击「检查满笺体状态」。

安装本版本后，Tampermonkey 可以通过脚本的更新地址检测后续版本。是否自动安装取决于扩展的更新设置。

## 字库
- 0.3：500 个汉字、52 个英文字母，共 575 个映射字符（含空格和标点）。
- 0.3.3：网页脚本（改进聊天切换与正文识别），内嵌 WOFF / TTF 并加入远程更新配置；未收录字符使用系统字体。
- [TTF 文件](manson-font.ttf)
- [试字页面源码](preview.html)
- [字形生成源码](build_font.py)，使用 Python 与 fontTools。

当前字库仍在扩充，字体不会改变官方客户端的显示。
