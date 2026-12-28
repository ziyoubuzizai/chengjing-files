# 橙镜文件 v1.3.4 精简版

基于 RustyFiles 1.3.4 的 Windows 便携定制版。

## 下载

- `ChengJingFiles-1.3.4-slim-win-x64.exe`（约 25.3 MB）：**单文件版**，下载后直接双击即用；首次运行自动解出到 `%LOCALAPPDATA%\ChengJingFiles`，之后启动不再解压
- `ChengJingFiles-1.3.4-slim-win-x64.zip`（约 25.1 MB）：便携版，解压后打开 `橙镜文件` 文件夹，双击第一层 `橙镜文件.lnk` 启动
- 校验值见 `SHA256SUMS.txt`

## 本版内容

- 移除 `rf-player` 内置视频/音频播放器，视频使用系统默认播放器打开
- 移除 `rf-nearby` 附近设备发现与 Ferry 文件互传及设置页
- 保留普通文件管理、本地搜索、压缩/解压、格式转换、视频缩略图
- 移除 Dock 任务栏接管、桌面接管、DirectLook 等侵入式组件
- 精简桌面/开始菜单设置入口和左侧标签分组
- 自定义黄色文件夹 + 橙红色放大镜图标，已嵌入 exe
- 便携包第一层附带相对路径快捷方式 `橙镜文件.lnk`，换目录解压仍可启动
- 提供单文件 exe 版：内嵌与 zip 版完全相同的组件（主程序、`rustyfiles_dialog.dll`、`rustyfiles-elevated.exe`），双击即用
- 默认关闭后台常驻与托盘图标：关闭窗口即完全退出，运行时不显示托盘图标（un_in_background = false、hide_tray_icon = true）
- 主程序 45.75 MB，zip 25.14 MB，单文件 exe 25.27 MB

## 说明

- 系统要求：Windows 10 / 11 x64
- 单文件版运行时数据保存在 `%LOCALAPPDATA%\ChengJingFiles`，删除该目录即可清除；便携版数据保存在程序目录 `data` 下
- 本版为基于 MIT 协议项目 RustyFiles 的非官方定制精简版
- 原项目：https://github.com/gelenmedya/rustyfiles