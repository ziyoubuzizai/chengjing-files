# 橙镜文件

> 基于开源文件管理器 **RustyFiles 1.3.4** 定制的 Windows 轻量便携版：保留普通文件管理与本地文件搜索，去掉任务栏接管、桌面接管和多余组件。

![橙镜文件](preview.png)

## 下载

[下载最新版 `ChengJingFiles-1.3.4-slim-win-x64.zip`](https://github.com/ziyoubuzizai/chengjing-files/releases/latest/download/ChengJingFiles-1.3.4-slim-win-x64.zip)

- 系统要求：Windows 10 / 11 x64
- 免安装便携版：压缩包约 25.1 MB，解压即用
- 压缩包第一层自带 `橙镜文件.lnk`，解压后打开 `橙镜文件` 文件夹双击即可启动
- 设置、索引与缓存保存在程序目录的 `data` 中，删除整个文件夹即可移除

## 这一版改了什么

- 专注 **普通文件管理器 + 本地搜索**，所有搜索只查本地索引，不联网搜资料
- 移除 **内置视频/音频播放器**（`rf-player`），视频改为使用 Windows 默认播放器打开
- 移除 **附近设备发现与 Ferry 文件互传**（`rf-nearby`）
- 移除 Dock 任务栏替换、桌面接管、DirectLook、设置入口等非必要界面与组件
- 保留：多标签文件管理、本地搜索、压缩包浏览/解压、格式转换、视频缩略图
- 使用定制图标：黄色文件夹 + 橙红色放大镜，已嵌入程序并用于快捷方式

## 使用

1. 下载并解压 `ChengJingFiles-1.3.4-slim-win-x64.zip`
2. 打开解压出的 `橙镜文件` 文件夹
3. 双击第一层的 `橙镜文件.lnk` 启动
4. 需要迁移时，直接复制整个 `橙镜文件` 文件夹即可，设置和数据都在 `data` 里

> 若系统提示未知发布者，这是个人定制的开源衍生版，可选择“更多信息 → 仍要运行”。

## 版本

| 版本 | 说明 |
|---|---|
| v1.3.4 精简版 | 基于 RustyFiles 1.3.4 去掉内置播放器、附近投送、任务栏/桌面接管等组件，主程序 45.75 MB |

## 开源与致谢

本项目是 [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) 的非官方定制精简版，遵循 MIT License。

- 原项目：RustyFiles，作者 Özer Güzel（gelenmedya）
- 原项目版权与许可声明见 [LICENSE](LICENSE)
- 本仓库仅提供定制版的发布说明、下载与反馈入口，非 RustyFiles 上游官方发行版