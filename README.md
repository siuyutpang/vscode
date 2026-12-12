# VS Code

My VS Code settings, keybindings, snippets and extensions for Windows.

**Windows** · [Linux](https://github.com/siuyutpang/vscode/tree/main)

## Restore on Windows

Install Git and VS Code, then close VS Code. Open PowerShell in a directory
where you want to keep the backup and make sure both `git` and `code` are on your PATH.

```powershell
git clone --branch windows https://github.com/siuyutpang/vscode.git vscode-windows
Set-Location .\vscode-windows
```

Back up any existing settings first. The following commands overwrite files
with matching names and leave other snippets in place.

```powershell
$userDir = Join-Path $env:APPDATA 'Code\User'
$snippetDir = Join-Path $userDir 'snippets'
New-Item -ItemType Directory -Force -Path $snippetDir | Out-Null
Copy-Item .\user-data\User\settings.json, .\user-data\User\keybindings.json -Destination $userDir -Force
Copy-Item .\user-data\User\snippets\*.json -Destination $snippetDir -Force
```

Install the extensions from the same PowerShell session. The list contains
extension IDs only, so versions may differ from the original installation.

```powershell
Get-Content .\extensions.txt | Where-Object { $_.Trim() } | ForEach-Object {
    code --install-extension $_.Trim()
}
```

## Machine-specific settings

- For the same appearance, install Iosevka, LXGW WenKai Mono and JetBrainsMono Nerd Font.
- In the restored `settings.json`, check `terminal.external.windowsExec` (Windows Terminal)
  and `java.configuration.runtimes` (JDK 17). Both use absolute paths.
