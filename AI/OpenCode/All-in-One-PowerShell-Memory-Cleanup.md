The script below stops OpenCode, permanently disables its background service, clears the cache, and applies the RAM-saving lsp and snapshot settings in one execution on Windows 11.

```powershell
# 1. Stop the OpenCode service and permanently disable background persistence
opencode service stop 2>$null
opencode service set disabled true

# 2. Force-kill any lingering OpenCode processes (add "bun" if you don't use Bun elsewhere)
Get-Process -Name "opencode", "opencode-cli", "opencode-pty" -ErrorAction SilentlyContinue | Stop-Process -Force

# 3. Clear the OpenCode package cache
$cachePath = "$env:USERPROFILE\.cache\opencode"
if (Test-Path $cachePath) {
    Remove-Item -Path "$cachePath\*" -Recurse -Force -ErrorAction SilentlyContinue
}

# 4. Create or update the global opencode.json config to disable LSPs and snapshots
$configDir = "$env:USERPROFILE\.config\opencode"
$configFile = "$configDir\opencode.json"

if (-not (Test-Path $configDir)) {
    New-Item -ItemType Directory -Path $configDir -Force | Out-Null
}

if (Test-Path $configFile) {
    # Back up existing config before modifying
    Copy-Item $configFile "$configFile.bak" -Force
    $config = Get-Content $configFile -Raw | ConvertFrom-Json
} else {
    $config = [PSCustomObject]@{
        '$schema' = 'https://opencode.ai'
    }
}

$config | Add-Member -NotePropertyName "lsp" -NotePropertyValue $false -Force
$config | Add-Member -NotePropertyName "snapshot" -NotePropertyValue $false -Force

$config | ConvertTo-Json -Depth 10 | Set-Content $configFile -Encoding UTF8

Write-Host "Done! OpenCode background service is disabled, cache cleared, and opencode.json updated." -ForegroundColor Green

```

What This Script Does Safely

• Preserves your existing settings: If you already have custom providers (such as local Ollama endpoints) or model settings in ~/.config/opencode/opencode.json, the script backs up the file to opencode.json.bak and merges "lsp": false and "snapshot": false without overwriting your existing configuration.
• Protects unrelated apps: It targets only opencode, opencode-cli, and opencode-pty rather than terminating all bun.exe instances on your machine.
• Keeps session history intact: It clears %USERPROFILE%\.cache\opencode to free memory and disk space while leaving your saved chat sessions in .local\share\opencode untouched.
