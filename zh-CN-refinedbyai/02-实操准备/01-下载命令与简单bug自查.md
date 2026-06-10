# 下载命令与简单 bug 自查

这一页给已经决定开始实操的人用。不要先理解所有命令，先复制、执行、看输出；出错时把完整报错发给 AI。

## 先打开终端

macOS：

```bash
open -a Terminal
```

Windows：

```powershell
wt
```

如果 Windows 没有 `wt`，在开始菜单搜索 `PowerShell`。

## macOS 一键准备

### 1. 安装 Xcode Command Line Tools

```bash
xcode-select --install
```

如果提示已经安装，直接下一步。

### 2. 安装 Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

安装后检查：

```bash
brew --version
```

### 3. 安装 Git、Node、Python、VS Code

```bash
brew install git node python
```

```bash
brew install --cask visual-studio-code
```

### 4. 安装 Codex CLI

```bash
npm install -g @openai/codex
```

### 5. 检查安装结果

```bash
git --version
```

```bash
node --version
```

```bash
npm --version
```

```bash
python3 --version
```

```bash
code --version
```

```bash
codex --version
```

```bash
codex doctor
```

## Windows 一键准备

### 1. 安装常用工具

```powershell
winget install --id Microsoft.VisualStudioCode -e
```

```powershell
winget install --id Git.Git -e
```

```powershell
winget install --id OpenJS.NodeJS.LTS -e
```

```powershell
winget install --id Python.Python.3.11 -e
```

安装完成后，关闭终端，重新打开 PowerShell。

### 2. 安装 Codex CLI

```powershell
npm install -g @openai/codex
```

### 3. 检查安装结果

```powershell
git --version
```

```powershell
node --version
```

```powershell
npm --version
```

```powershell
python --version
```

```powershell
code --version
```

```powershell
codex --version
```

```powershell
codex doctor
```

## Codex 常用命令

登录：

```bash
codex login
```

启动交互模式：

```bash
codex
```

在指定文件夹启动：

```bash
codex -C /你的/项目/文件夹
```

让 Codex 执行一次性任务：

```bash
codex exec "请检查这个项目的 README 是否清楚，并给出修改建议"
```

更新 Codex：

```bash
codex update
```

诊断本机状态：

```bash
codex doctor
```

查看帮助：

```bash
codex --help
```

## 新建第一个项目文件夹

macOS：

```bash
mkdir -p ~/Desktop/vibe-demo
```

```bash
cd ~/Desktop/vibe-demo
```

```bash
code .
```

Windows：

```powershell
mkdir "$env:USERPROFILE\Desktop\vibe-demo"
```

```powershell
cd "$env:USERPROFILE\Desktop\vibe-demo"
```

```powershell
code .
```

## 最小环境自查

在终端里逐条执行：

```bash
pwd
```

```bash
ls
```

```bash
git --version
```

```bash
node --version
```

```bash
npm --version
```

```bash
codex doctor
```

如果是 Windows，`ls` 也能用；不行就用：

```powershell
dir
```

## 简单 bug 自查

### 1. command not found / 不是内部或外部命令

意思：系统找不到这个命令。

先查安装位置：

```bash
which node
```

```bash
which npm
```

```bash
which codex
```

Windows 用：

```powershell
where node
```

```powershell
where npm
```

```powershell
where codex
```

处理方法：

1. 关闭终端重新打开。
2. 确认软件真的安装成功。
3. 把 `which` 或 `where` 的输出发给 AI。

### 2. npm install 失败

先看 npm 是否可用：

```bash
npm --version
```

清理缓存后重试：

```bash
npm cache verify
```

```bash
npm install -g @openai/codex
```

如果报网络错误，通常是网络、代理、DNS 或 registry 问题。把完整报错发给 AI，不要只截最后一行。

### 3. permission denied / EACCES

意思：当前用户没有权限写入目标目录。

先查 npm 全局目录：

```bash
npm config get prefix
```

处理方法：

1. 不要急着乱加 `sudo`。
2. 把 `npm config get prefix` 和完整报错发给 AI。
3. 如果只是自己电脑学习，可以让 AI 帮你把 npm 全局目录改到用户目录。

### 4. codex doctor 显示网络不可达

先确认普通网页能不能打开。

再执行：

```bash
codex doctor
```

如果出现 `unreachable`、`Could not resolve host`、`connect failed`，通常检查：

1. 网络是否正常。
2. 代理或 VPN 是否可用。
3. 终端是否继承了代理配置。
4. 当前模型服务是否需要额外登录或 API key。

把 `codex doctor` 的完整输出发给 AI，重点让它看 `Connectivity`、`Configuration` 和 `auth`。

### 5. code 命令打不开 VS Code

先确认 VS Code 能从图标打开。

macOS 可以在 VS Code 里按：

```text
Command + Shift + P
```

然后搜索：

```text
Shell Command: Install 'code' command in PATH
```

执行后重新打开终端，再试：

```bash
code --version
```

### 6. Python 命令不一致

macOS 常用：

```bash
python3 --version
```

Windows 常用：

```powershell
python --version
```

如果教程里写 `python`，但你的电脑只有 `python3`，把命令里的 `python` 换成 `python3`。

### 7. 端口被占用

常见报错：`address already in use`、`port already in use`。

macOS 查 3000 端口：

```bash
lsof -i :3000
```

Windows 查 3000 端口：

```powershell
netstat -ano | findstr :3000
```

处理方法：

1. 换一个端口，比如 `3001`、`5174`、`8001`。
2. 或把占用端口的旧程序关掉。
3. 不确定哪个程序占用，就把查询结果发给 AI。

## 报错时直接复制给 AI 的模板

```text
我在做 Vibecoding 实操启动，当前系统是：
目标是：
我执行的命令是：
完整报错如下：

请你先判断这是安装问题、路径问题、网络问题、权限问题还是工具本身问题。
然后给我一步一步排查命令。每次只给 1-3 条命令，不要一次性给太多。
```

## 不要做的事

1. 不要只发“报错了”，要发完整命令和完整报错。
2. 不要看到权限错误就马上乱用 `sudo`。
3. 不要同时安装很多同类工具，先把 Git、Node、npm、Codex 跑通。
4. 不要在公开文档里粘贴 API key、App Secret、webhook、chat id。

