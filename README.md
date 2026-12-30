$agentFolder = (Get-Location).Path
$startupFolder = [Environment]::GetFolderPath('Startup')
$wsh = New-Object -ComObject WScript.Shell
$shortcut = $wsh.CreateShortcut((Join-Path $startupFolder 'Creed Print Agent.lnk'))
$shortcut.TargetPath = "$env:WINDIR\System32\wscript.exe"
$shortcut.Arguments = "`"$agentFolder\run-hidden.vbs`""
$shortcut.WorkingDirectory = $agentFolder
$shortcut.Save()
Start-Process "$env:WINDIR\System32\wscript.exe" -ArgumentList "`"$agentFolder\run-hidden.vbs`""
