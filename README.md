# raylib-cheatsheet-zh
### raylib 中文速查表（重译版）


基于 [raylib 官方英文速查表 v6.2](https://www.raylib.com/cheatsheet/cheatsheet.html) 逐条重新翻译，覆盖全部 **619 个函数、35 个结构体、26 个颜色宏**。

>  **在线版**：<https://carbon-atom.github.io/raylib-cheatsheet-zh/raylib_cheatsheet_zh.html>

## 特性

- 内容（Markdown）与界面（HTML）分离，改内容只动 MD，改样式只动 HTML
- 深色模式默认开启，浅色可切换，选择会记住
- 支持 Ctrl+K 搜索函数名 / 中文说明
- 点击函数签名一键复制到剪贴板
- 左侧模块导航，滚动时自动跟随高亮
- 全部数据内嵌，离线可用

## 文件说明

| 文件 | 作用 |
|---|---|
| `raylib_cheatsheet_zh.md` | 内容源：619 个函数签名 + 中文译文 + 结构体 + 颜色表 |
| `raylib_cheatsheet_zh.html` | 界面壳：读取同目录 MD 并美化渲染，默认深色 |
| `README.md` | 本文件 |

## 本地使用

```bash
# 克隆仓库
git clone https://github.com/Carbon-Atom/raylib-cheatsheet-zh.git
cd raylib-cheatsheet-zh

# 起本地服务（Python 自带，无需安装）
python -m http.server 8123

# 浏览器打开
# http://localhost:8123/raylib_cheatsheet_zh.html
```

>  直接双击 HTML 打开会因浏览器安全限制无法读取 MD，请用上面的方式。

## 数据来源

函数签名与原始英文注释来自 [raysan5/raylib](https://github.com/raysan5/raylib) 的 `src/raylib.h` 与官方速查表。中文译文为重新翻译，修正了此前社区译本中存在的机翻与"诗人化"问题（例如 `DrawRing` 曾译作"牵引环"、`MemFree` 译作"内部内存可用"、`.wav` 译作"瓦夫"等）。

## 致谢

- [Ramon Santamaria (@raysan5)](https://github.com/raysan5) 与 raylib 社区
- 此前社区译本（恒星联盟 Macky & HJQ）提供了最初的中文基础
- Qwen4-MAX提供内容整理翻译和书写代码服务

## 许可证

- raylib 库本身：[zlib/libpng](https://github.com/raysan5/raylib/blob/master/LICENSE)
- 本中文译文：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

欢迎提交 Issue 或 Pull Request 修正译文。
