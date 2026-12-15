# Windows 安装与首次运行

Mac 用户请查看 [macOS 测试版安装说明](README.md#macos-测试版)。

FrameFlow 的 Windows 安装包适用于 x64 系统，内置桌面运行时。启动时自动检查 FFmpeg 和 FFprobe，缺少时联网下载、校验并安装。自 v0.1.15 起，工作台会自动查找 ChatGPT 或 Codex 客户端内置的 Codex CLI。下文介绍独立 CLI 的安装方法，已有可用 CLI 的用户可以直接安装 FrameFlow。[FrameFlow Releases](https://github.com/passerA/frameflow-releases/releases)

## 交给 Codex 安装

在目标 Windows 电脑上，请 Codex 打开 FrameFlow 下载仓库首页并安装。首页提供可直接执行的下载、安装、启动和验收步骤。本文用于手动安装和排查连接问题。[FrameFlow 下载仓库首页](https://github.com/passerA/frameflow-releases)

## 1. 准备 Codex CLI

在 Windows PowerShell 中检查是否已有原生 CLI。使用日常启动 FrameFlow 的 Windows 用户执行，便于共用本机 CLI 登录会话。

```powershell
Get-Command codex.exe -CommandType Application -ErrorAction SilentlyContinue
```

找不到、只有 `codex.cmd` 或 `codex.ps1`、或者已有的 `codex.exe` 无法运行时，使用 OpenAI 的 Windows 独立安装程序。它会为当前用户配置 CLI。设备由组织管理时，使用组织批准的安装方式。[OpenAI Windows CLI 安装说明](https://learn.chatgpt.com/docs/enterprise/windows-deployment#deploy-codex-cli-on-windows)

```powershell
$codexSetup = Join-Path $env:TEMP 'openai-codex-install.ps1'
Invoke-WebRequest -UseBasicParsing -Uri 'https://chatgpt.com/codex/install.ps1' -OutFile $codexSetup -ErrorAction Stop
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $codexSetup
if ($LASTEXITCODE -ne 0) { throw 'Codex CLI 安装未完成' }
```

安装后新开 PowerShell，核对实际启动的文件路径、版本和登录状态。保留独立安装程序生成的完整目录。

```powershell
$nativeCodex = Get-Command codex.exe -CommandType Application -ErrorAction SilentlyContinue
$codexExe = if ($nativeCodex) { $nativeCodex.Source } else {
    Join-Path $env:LOCALAPPDATA 'Programs\OpenAI\Codex\bin\codex.exe'
}
if (-not (Test-Path -LiteralPath $codexExe -PathType Leaf)) { throw '找不到 codex.exe，请检查 CLI 安装目录' }
$codexExe
& $codexExe --version
if ($LASTEXITCODE -ne 0) { throw 'codex.exe 无法运行' }
& $codexExe login status
```

若尚未登录，在同一个 PowerShell 中运行以下命令，由本人完成浏览器登录，然后复查状态。凭据留在本机 Codex 的认证存储中。浏览器回跳失败时，可以按 OpenAI 指南使用账户或组织已启用的设备码登录。[Codex 登录与诊断](https://learn.chatgpt.com/docs/auth#check-authentication-or-sign-out)

```powershell
& $codexExe login
& $codexExe login status
```

## 2. 安装并打开 FrameFlow

从最新正式版下载 `FrameFlow-<版本>-win-x64.exe`，运行安装向导，再从开始菜单打开「FrameFlow」。发行包未做 Windows 代码签名，系统可能显示 SmartScreen 提示。遇到提示时核对下载来源、文件名与版本，由当前用户在本机处理。[Windows x64 安装包下载页](https://github.com/passerA/frameflow-releases/releases)

也可由 Codex 在 PowerShell 下载Windows x64 安装包，核验 GitHub 提供的 SHA-256 并打开可见的安装向导。

```powershell
$releases = Invoke-RestMethod -Uri 'https://api.github.com/repos/passerA/frameflow-releases/releases?per_page=100' -ErrorAction Stop
$release = $releases | Where-Object {
    -not $_.draft -and -not $_.prerelease -and $_.tag_name -match '^v[0-9]+\.[0-9]+\.[0-9]+$' -and
    $_.assets.name -contains ("FrameFlow-" + $_.tag_name.Substring(1) + "-win-x64.exe")
} | Sort-Object { [version]$_.tag_name.Substring(1) } -Descending | Select-Object -First 1
$version = $release.tag_name -replace '^v', ''
$asset = $release.assets | Where-Object { $_.name -eq "FrameFlow-${version}-win-x64.exe" } | Select-Object -First 1
if (-not $asset) { throw '最新发行版没有找到Windows x64 安装包' }
$frameFlowSetup = Join-Path $env:TEMP $asset.name
Invoke-WebRequest -UseBasicParsing -Uri $asset.browser_download_url -OutFile $frameFlowSetup -ErrorAction Stop
if ($asset.digest) {
    $hash = (Get-FileHash -LiteralPath $frameFlowSetup -Algorithm SHA256).Hash
    if ("sha256:$hash" -ine $asset.digest) { throw '安装包 SHA-256 校验失败' }
}
Start-Process -FilePath $frameFlowSetup
```

## 3. 验证工作台连接

1. 打开右上角「设置与模型连接 → 智能体」。`Codex` 卡片应显示「已连接」。
2. 打开「模型与思考深度」，确认列表显示当前账号实际可选的模型。「跟随 Codex」是默认选项，实际模型列表才说明 FrameFlow 已从本机 Codex app-server 取到模型目录。
3. 在演示项目「雨停之前」或临时测试项目打开导演助手，发送 `只回复 FRAMEFLOW_OK。不要调用工具或修改项目。`，确认助手返回文字。这个步骤验证 FrameFlow、CLI 与模型服务的完整链路。
4. 在「本地与存储」核对桌面版本和媒体工具状态。安装后也可在此检查 FrameFlow 更新。

## 连接失败时

| 现象 | 处理方式 |
| --- | --- |
| 终端找不到 `codex.exe`，或工作台显示「未连接」 | 核对 CLI 的实际路径。安装 CLI 后重新开 PowerShell，完全退出并重启 FrameFlow。仍未连接时，按下方方法用绝对路径启动。 |
| 显示「未登录」 | 用同一 Windows 用户、同一个 `codex.exe` 在 PowerShell 执行 `login` 和 `login status`，完成浏览器登录后重新打开工作台。 |
| 显示「已连接」，模型列表为空或报错 | 在设置里点击「重试」。检查 CLI 版本、账号的 Codex 权限，以及启动 FrameFlow 的 Windows 会话能否访问 Codex 服务。更新 CLI 时沿用同一个安装渠道，再重新验证。 |
| 模型列表可见，导演助手没有回复 | 记录助手实际显示的错误，核对模型选择和账户权限。可先使用「跟随 Codex」，再用同一临时测试项目执行文字验证。 |

若终端可运行 CLI 而 FrameFlow 找不到它，完全退出 FrameFlow 后，把 `CODEX_PATH` 指向上面已经通过版本和登录检查的原生 `codex.exe`，再从同一个 PowerShell 启动。若安装时改过 FrameFlow 的安装位置，把下面的应用路径替换成实际位置。

```powershell
$env:CODEX_PATH = $codexExe
$frameFlowExe = Join-Path $env:LOCALAPPDATA 'Programs\frameflow-studio\FrameFlow.exe'
if (-not (Test-Path -LiteralPath $frameFlowExe -PathType Leaf)) { throw '请将 FrameFlow 路径换为实际安装位置' }
Start-Process -FilePath $frameFlowExe
```

确认连接后，如需从开始菜单继续复用这个 CLI 路径，可保存为当前用户的环境变量。开始菜单仍使用旧环境时，可在下次登录 Windows 后再验证。

```powershell
[Environment]::SetEnvironmentVariable('CODEX_PATH', $codexExe, 'User')
```

这项配置适用于首次安装和使用默认 CLI 路径的工作台。若此前通过其他方式配置过一个显式的 FrameFlow CLI 路径，应核对该路径是否仍有效。

交给 Codex 排查时，提供应用版本、CLI 路径和版本、登录状态、连接卡文字以及实际报错。账户密码、验证码、API Key 和认证文件留在本机。
