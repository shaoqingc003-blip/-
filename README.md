# 龙虎路图（安卓版）
## 方式一：GitHub 在线打包 APK（不用装任何东西）
1. 新建一个 GitHub 仓库，把本文件夹里的所有文件（含隐藏的 .github 文件夹）上传。
2. 打开仓库的 Actions 页，等「Build APK」跑完（约 3~5 分钟）。
3. 在运行结果底部的 Artifacts 里下载 longhu-apk，解压得到 app-debug.apk，传到手机安装（需允许安装未知来源应用）。
## 方式二：本机用 Android Studio
npm install && mkdir www && cp index.html www/ && npx cap add android && npx cap open android，然后 Build > Build APK。
## 方式三：不打包，直接当 App 用
把 index.html 放到任意 https 网址，用手机 Chrome 打开，菜单里选「添加到主屏幕」。
