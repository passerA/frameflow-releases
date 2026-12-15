# 帧序 FrameFlow 桌面版下载

[下载最新版本](https://github.com/passerA/frameflow-releases/releases/latest) · macOS Apple 芯片、macOS Intel、Windows x64。桌面版内置运行时，自 v0.1.14 起会在首次启动时检查 FFmpeg 和 FFprobe。缺少时需要联网安装，升级后可复用。

## macOS 测试版

1. 打开苹果菜单 →「关于本机」。从 v0.1.15 起，在[版本列表](https://github.com/passerA/frameflow-releases/releases)按芯片下载。显示 Apple M 系列时选择 `FrameFlow-<版本>-mac-arm64.dmg`，显示 Intel 处理器时选择 `FrameFlow-<版本>-mac-x64.dmg`。
2. 退出旧版，打开 DMG，把 FrameFlow 拖到「应用程序」。推出磁盘映像，从安装位置打开 FrameFlow。
3. 测试版采用固定自签名，尚未经过 Apple 公证。首次打开可能提示无法验证开发者。确认来源并核对 GitHub 标注的 SHA-256 后，按 [Apple 的安全打开说明](https://support.apple.com/zh-cn/102445)处理。校验不一致时请勿运行。

已安装 [v0.1.14 通用版](https://github.com/passerA/frameflow-releases/releases/tag/v0.1.14) 的用户可以直接在应用内检查更新，工作台会自动选择适合这台 Mac 的架构。v0.1.12 和 v0.1.13 会先升级到通用版，再升级到分架构版本。首次安装或从 v0.1.11 及更早版本升级需要手动安装一次。安装位置可写时，应用会在后台下载并校验更新，在正常退出时安装。也可以在制作任务完成后点击「重启以更新」。

从 v0.1.15 起，工作台自动查找 ChatGPT 或 Codex 客户端内置的 Codex CLI。可在「工作台设置 → 智能体」核对登录情况并重新检查。已登录时，Codex 可调用专用工具安装 FFmpeg 和 FFprobe，失败时尝试切换网络通道，可能消耗模型额度。CLI 不可用时工作台自行安装。下载文件会校验 SHA-256，可在「工作台设置 → 本地与存储」重试。

## Windows x64 安装入口

用户提供本仓库地址并要求安装 FrameFlow 时，请在目标 Windows 电脑上用当前用户的 PowerShell 依次执行下面的步骤。复用已经可用的组件，从 Releases 下载桌面版。完成账户登录后继续安装、启动和验收。

### 1. 准备原生 Codex CLI 并核对登录

在同一个 PowerShell 会话中保留 `$codexExe` 供后续启动使用。找不到能运行的原生 `codex.exe` 时，以下命令会运行 OpenAI 的 Windows 独立安装程序。[官方 CLI 安装说明](https://learn.chatgpt.com/docs/enterprise/windows-deployment#deploy-codex-cli-on-windows)

```powershell
if ($env:OS -ne 'Windows_NT') { throw '请在要运行 FrameFlow 的 Windows 电脑上执行' }
$defaultCodex = Join-Path $env:LOCALAPPDATA 'Programs\OpenAI\Codex\bin\codex.exe'
$nativeCodex = Get-Command codex.exe -CommandType Application -ErrorAction SilentlyContinue
$codexExe = if ($nativeCodex) { $nativeCodex.Source } else { $defaultCodex }
$codexReady = $false
if (Test-Path -LiteralPath $codexExe -PathType Leaf) {
    & $codexExe --version
    $codexReady = $LASTEXITCODE -eq 0
}
if (-not $codexReady) {
    $codexSetup = Join-Path $env:TEMP 'openai-codex-install.ps1'
    Invoke-WebRequest -UseBasicParsing -Uri 'https://chatgpt.com/codex/install.ps1' -OutFile $codexSetup -ErrorAction Stop
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File $codexSetup
    if ($LASTEXITCODE -ne 0) { throw 'Codex CLI 安装未完成' }
    $codexExe = $defaultCodex
    & $codexExe --version
    if ($LASTEXITCODE -ne 0) { throw '请核对原生 codex.exe 的实际路径' }
}
& $codexExe login status
```

若尚未登录，运行 `& $codexExe login`，由当前 Windows 用户在浏览器完成登录。再运行 `& $codexExe login status`，确认登录成功后继续。设备受组织策略管理时，使用组织批准的安装和登录方式。[Codex 认证说明](https://learn.chatgpt.com/docs/auth#check-authentication-or-sign-out)

### 2. 下载、安装并启动 Windows 桌面版

首次安装或需要升级时，下载最新正式版的 `FrameFlow-<版本>-win-x64.exe` 并核对 GitHub 返回的 SHA-256。已有可用的当前版本时，可从启动部分开始。若工作台已经打开，先让它正常退出，再安装或用新的 CLI 路径启动。

```powershell
$releases = Invoke-RestMethod -Uri 'https://api.github.com/repos/passerA/frameflow-releases/releases?per_page=100' -ErrorAction Stop
$release = $releases | Where-Object {
    -not $_.draft -and -not $_.prerelease -and $_.tag_name -match '^v[0-9]+\.[0-9]+\.[0-9]+$' -and
    $_.assets.name -contains ("FrameFlow-" + $_.tag_name.Substring(1) + "-win-x64.exe")
} | Sort-Object { [version]$_.tag_name.Substring(1) } -Descending | Select-Object -First 1
$version = $release.tag_name -replace '^v', ''
$asset = $release.assets | Where-Object { $_.name -eq "FrameFlow-${version}-win-x64.exe" } | Select-Object -First 1
if (-not $asset) { throw '最新发行版缺少 Windows x64 安装包' }
$setup = Join-Path $env:TEMP $asset.name
Invoke-WebRequest -UseBasicParsing -Uri $asset.browser_download_url -OutFile $setup -ErrorAction Stop
if ($asset.digest) {
    $hash = (Get-FileHash -LiteralPath $setup -Algorithm SHA256).Hash
    if ("sha256:$hash" -ine $asset.digest) { throw '安装包 SHA-256 校验失败' }
}
$installed = Start-Process -FilePath $setup -ArgumentList '/S' -Wait -PassThru
if ($installed.ExitCode -ne 0) { throw "FrameFlow 安装未完成（退出码 $($installed.ExitCode)）" }
```

桌面安装包未做代码签名。若 Windows 要求确认，请由用户在本机核对来源后处理。安装完成后，在同一个 PowerShell 会话中启动工作台。以下命令先读取安装记录。仍找不到时，使用开始菜单快捷方式指向的 `FrameFlow.exe` 路径。

```powershell
$env:CODEX_PATH = $codexExe
$installDir = Get-ItemPropertyValue -LiteralPath 'HKCU:\Software\1ea1dc3e-9b99-5a68-ba6d-1aad215c7aa2' -Name InstallLocation -ErrorAction SilentlyContinue
if (-not $installDir) { $installDir = Join-Path $env:LOCALAPPDATA 'Programs\frameflow-studio' }
$frameFlowExe = Join-Path $installDir 'FrameFlow.exe'
if (-not (Test-Path -LiteralPath $frameFlowExe -PathType Leaf)) { throw '请通过开始菜单快捷方式核对 FrameFlow.exe 的实际路径' }
Start-Process -FilePath $frameFlowExe
```

### 3. 在 FrameFlow 内验收

1. 打开「设置与模型连接 → 智能体」，确认 Codex 卡片显示「已连接」。
2. 打开「模型与思考深度」，确认出现账号可用的模型选项。「跟随 Codex」是默认选项。
3. 在演示项目「雨停之前」或临时测试项目的导演助手中发送 `只回复 FRAMEFLOW_OK。不要调用工具或修改项目。`，确认得到文字回复。
4. 汇报 FrameFlow 版本、实际使用的 `codex.exe` 路径和版本、登录状态、模型列表与助手回复。某一步无法验收时，说明具体卡在哪一步并继续处理可执行的步骤。

连接报错、已有 CLI 路径失效或希望通过开始菜单复用 `CODEX_PATH` 时，查看详细排查步骤。[安装和连接诊断](INSTALL.md)

## 自动更新

Windows 版可在「设置与模型连接 → 更新与反馈」检查更新。下载完成后，选择「安装并重启」。
