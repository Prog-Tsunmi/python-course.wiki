# 安卓 APK

## 给普通用户：用安装引导页

非开发者不必读下面的打包细节。手机浏览器打开安装引导页：

**<https://prog-tsunmi.github.io/python-course/install.html>**

它会自动识别手机品牌与 Android 版本，直接给出你这一台机器的路径：

1. 点「下载 APK」，得到 `python-course-<版本>-debug.apk`（v1.9.2 为 5,296,651 字节）
2. 按页面给出的品牌路径允许「安装未知应用」（Android 14 起按来源逐个授权）
3. 小米 / 华为 / 荣耀还需先退出「纯净模式」
4. Play Protect 提示「未识别应用」时选「更多详情 → 仍要安装」
5. 首次打开会下载 Pyodide（约 10 MB），之后可离线做题

微信 / QQ 内置浏览器无法直接下载，需要点右上角「…」→「在浏览器打开」。装不上时的排查表（解析包错误、应用未安装、被安全中心拦截等）也在该页面。

**升级前必须先导出进度**：每次 CI 构建都会重新生成 debug 证书，签名因此每版不同，覆盖安装会提示「应用未安装」，只能卸载重装，而卸载会清空 App 里的学习记录。正确顺序：旧版「导出进度」→ 卸载 → 装新版 → 「导入进度」。

## 打包方式

项目用 **Capacitor WebView 壳**打包，不是把教程改写成原生 Android：App 里跑的仍是同一个静态站点，进度、笔记、错题、考试记录保存在 App 沙盒的 `localStorage`。

- `npm run build:mobile` 把 `index.html`、`assets/`、`content/` 复制到 `www/`，不注入任何频道变量
- `npm run android:apk` 一步完成网页同步、写入 `versionCode` / `versionName`、构建 debug APK
- 产物：`android/app/build/outputs/apk/debug/app-debug.apk`

## 手动构建

本机需要 Java 17+ 与 Android SDK 35：

```bash
npm install
npx cap add android      # 首次
npm run android:apk
```

## CI 构建

`.github/workflows/android.yml` 会在 GitHub Actions 上装 Node 22、Java 21、Android SDK，临时生成 `android/` 工程并执行 `gradle assembleDebug`，上传 `app-debug.apk` 作为构建产物，并按标签发布到 Releases（例如 `v1.9.2-android`）。

## 版本号

版本由 `package.json` 驱动：`version` 决定 `versionName`，`androidVersionCode` 决定 `versionCode`（当前为 15）。发布前记得同时检查 `assets/js/app.js` 的 `SITE_VERSION` 与 `sw.js` 的 `CACHE`。

## 重要限制

- **debug 签名**：Release 里的 APK 用 Android 默认 debug keystore 签名（证书 `CN=Android Debug`，由构建机当场生成），`android:debuggable` 为真，面向个人安装与内测，**不适合**公开分发或处理敏感数据；证书每版不同，这也是「应用未安装」的根因
- **首次运行需联网**：需要下载 Pyodide（约 10 MB）。想完全离线要预装 Pyodide 与 pandas / BeautifulSoup，体积会显著变大
- **用本机 Python 跑的内容仍跑不了**：`input()`、`sqlite3`、真实网络请求、matplotlib 绘图、真实多线程，与网页端限制一致
- **导出进度**：App 内会调系统分享面板存 JSON 或发给其他 App；导入走系统文件选择器
- **返回键**：已接到站点路由，有上一页就返回上一页，首页再按一次退出

## 更新与缓存

安装新版本时，Service Worker 会替换旧缓存。若发现打开后仍是旧界面，杀掉进程重开或清除应用数据即可（会丢进度，先导出备份）。

## 相关页面

- 站点功能与进度迁移：[[功能说明]]
- 打包相关的构建脚本与 CI 门禁：[[开发者指南]]
