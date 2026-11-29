# PC Guy

[English](README.md) | 中文

> 由 [samai.cc](https://samai.cc) 集团出品的系统管理与 AI 助手工具箱，支持 Windows / macOS / Linux。

PC Guy 是一款用 Go 编写的 Windows 桌面工具，内置基于 Web 的管理面板和系统托盘图标，帮助你轻松优化和维护 Windows 电脑。

## 功能特性
- **🤖 AI 智能助手**：内置 AI 对话助手，支持自然语言交互。用户可直接在面板中与 AI 对话，咨询系统问题、获取操作建议、让 AI 帮助分析电脑状况并执行任务

- **内存清理**：扫描内存占用，一键通过清空进程工作集释放内存。
- **CPU 监控**：查看 CPU 占用、核心数、温度（部分设备可能不支持温度）及进程数。
- **进程管理**：列出所有进程及其 CPU/内存占用，按占用排序，并终止可疑或高占用进程（自动刷新）。
- **垃圾清理**：扫描并清理系统临时文件、回收站、浏览器缓存、Windows 日志、预读取文件和最近文档。
- **软件管理**：列出已安装软件，一键卸载。
- **启动项管理**：查看 / 启用 / 禁用 / 删除启动项（注册表 Run 键与启动文件夹）。
- **强制删除**：递归强制删除文件夹（忽略只读 / 隐藏属性）。
- **智能体接管**：内置 `samcommand` 服务。临时开启“接管模式”，让另一个 AI 智能体通过公开 URL 远程执行命令以协助排障；面板会显示公开地址与鉴权 token —— 用完后关闭即可。
- **系统托盘**：右键菜单包含互斥的“开机启动 / 取消开机启动”、“开启/关闭接管模式”、“管理面板”和“退出”。

## 下载与安装

### 方式一：路由安装器（推荐）

`pcguy-online-installer.exe`（约 68 KB，零运行时依赖）自动探测 ModelScope CDN、GitHub 直连及三个 GitHub 加速镜像的首字节延迟，选择最快路由下载最新版安装包，SHA-256 校验通过后自动启动安装：

- 从 [Releases](https://github.com/samaidev/pcguy_r/releases) 最新发布（统一发布：安装包 + 在线安装器）下载 `pcguy-online-installer.exe`
- 双击运行即可，全自动：探测路由 -> 下载（失败自动切换下一路由）-> 校验 -> 启动安装

### 方式二：手动下载

前往 [Releases](https://github.com/samaidev/pcguy_r/releases) 页面，下载最新的 `PCGuy-setup-x.x.x.exe` 安装包，双击安装即可；桌面和开始菜单都会创建快捷方式。

便携版（`PCGuy-x.x.x-portable.zip`，免安装）随每个 Release 附带，并镜像保存在本仓库中。

### macOS 一行安装（Intel，安装到 /Applications）

下载最新 dmg 安装到 `/Applications`、清除 Gatekeeper 隔离标记（ad-hoc 签名），并自动清理：

```bash
TAG=$(basename "$(curl -sLo /dev/null -w '%{url_effective}' https://github.com/samaidev/pcguy_r/releases/latest)") && curl -sL "https://github.com/samaidev/pcguy_r/releases/download/$TAG/PCGuy-${TAG#v}-macos-amd64.dmg" -o /tmp/PCGuy.dmg && hdiutil attach /tmp/PCGuy.dmg -nobrowse -quiet && cp -R "/Volumes/PC Guy/PC Guy.app" /Applications/ && hdiutil detach "/Volumes/PC Guy" -quiet && xattr -dr com.apple.quarantine "/Applications/PC Guy.app" && rm -f /tmp/PCGuy.dmg && echo "PC Guy 已安装 -> /Applications"
```

> Apple Silicon：当前为 Intel(amd64) 版本，经 Rosetta 2 运行；原生 arm64 可在主仓库用 `ARCH=arm64 scripts/packaging/macos/build_macos_app.sh` 构建。

### Linux 一行安装（安装到 /usr/local/bin）

把最新桌面版二进制装到 `/usr/local/bin/pcguy`：

```bash
TAG=$(basename "$(curl -sLo /dev/null -w '%{url_effective}' https://github.com/samaidev/pcguy_r/releases/latest)") && curl -sL -o /tmp/pcguy-linux "https://github.com/samaidev/pcguy_r/releases/download/$TAG/PCGuy-${TAG#v}-linux-amd64" && chmod +x /tmp/pcguy-linux && sudo mv /tmp/pcguy-linux /usr/local/bin/pcguy && echo "PC Guy 已安装 -> /usr/local/bin/pcguy (运行: pcguy)"
```

> Linux 需要带 WebKitGTK 4.1 运行库（`libwebkit2gtk-4.1-0`、`libgtk-3-0`）的桌面会话，缺失时用系统包管理器安装。构建已由主仓库打包脚本（`scripts/packaging/linux/`）验证；proot 测试机上 GUI 未能完整启动，真实桌面会话为目标环境。

> 维护者提示：发布新版本后，运行 `python tools/make_manifest.py <版本号> PCGuy-setup-<版本号>.exe` 重新生成并提交 `manifest.txt`；同时请把安装包上传到 ModelScope `luoyunlan168/pcguy_r`。路由器通过该清单校验完整性，发新版本无需重新编译路由器。

**最新版本：v1.1.14** — 内置 `samcommand` v1.9.0：

- 智能体接管模式的文件传输现在支持 **最大 1GB 的文件**，采用 **分片断点续传** —— 传输中断后自动从服务端确认的字节位续传，不再从 0 重传。
- Web 终端前置英文提示：上传仅支持 1GB 以内（分片断点续传）；超限文件在任何字节发出前即被拒绝，避免白上传。
- 针对 aitun 隧道的稳定性优化：自适应分片大小、指数退避 + 抖动重试、逐分片完整性校验。

## 使用

启动后，PC Guy 图标出现在系统托盘。右键可打开管理面板或退出。

界面默认英文，同时支持中文。可通过面板右上角按钮或启动参数切换：

```bash
pcguy.exe            # 英文（默认）
pcguy.exe --lang zh # 中文
```

## 关于 samai.cc

samai.cc 是一个专注于 AI 与系统工具开发的团队，致力于通过智能化手段帮助用户更好地使用计算机。详见 <https://samai.cc>。
