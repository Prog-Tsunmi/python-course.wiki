# 小白学 Python · 项目 Wiki

纯静态、无后端的闯关式 Python 教程站：**78 节课、165 道可自动判分练习**，覆盖 Python 基础 / 进阶 / 工程化与发布 / 爬虫 / 数据分析 / Pygame 游戏开发 / API 接入七个板块。所有代码在你的浏览器里用 Pyodide 本地运行，进度存在 `localStorage`，不注册、不传服务器。

| 入口 | 地址 |
| --- | --- |
| 在线站点 | <https://prog-tsunmi.github.io/python-course/> |
| Android APK | 仓库 Releases 中的 `python-course-<版本>-debug.apk` |
| 当前版本 | 1.9.2 |

## 30 秒上手

```bash
git clone https://github.com/Prog-Tsunmi/python-course.git
cd python-course
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

首页点「开始学习」→ 选学习模式（闯关 / 自由 / 复习）→ 进章节写代码 → 点「运行」或「提交判题」。第一次运行会下载 Pyodide（约 10 MB），等 5–20 秒。

## Wiki 导航

| 页面 | 你会看到什么 |
| --- | --- |
| [[快速开始]] | 本地运行、部署到 GitHub Pages、常见问题排查 |
| [[课程体系]] | 七个板块、78 节内容地图、165 道练习、8 张考试卷与解锁条件 |
| [[功能说明]] | 路由、三种学习模式、笔记、错题本、间隔复习、每日目标、练习中心、编辑器、报告与证书、进度导入导出 |
| [[开发者指南]] | 目录结构、判题协议、怎么自己加课、自测命令、CI 门禁 |
| [[安卓 APK]] | Capacitor 打包流程、版本号、debug 签名说明与限制 |
| [[安全与漏洞上报]] | 安全边界、漏洞上报流程、供应链加固现状 |
| [[多语言与文档]] | 站点五语言切换与仓库多语言 README / Security Policy |

## 这个项目刻意「不做」什么

- 没有账号、没有云端同步、没有排行榜、没有后端。换设备靠导出 / 导入一份 JSON。
- 判题不是沙箱：判题脚本和你的代码在同一命名空间，这是学习站而不是考试系统。
- 不支持 `input()`、`sqlite3`、真实网络请求、matplotlib 绘图、真实多线程——相关示例都标了「需本地运行」，需要时请在本机跑。

更多边界说明见 [[安全与漏洞上报]]。

## 许可

本项目采用 Tsunmi Source Available License v3.5（非 OSI 开源许可），条款见仓库根目录 `LICENSE`。Copyright (c) 2026 tsunmi.
