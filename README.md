PS D:\print-agent> $agentFolder = (Get-Location).Path $startupFolder = [Environment]::GetFolderPath('Startup') $wsh = New-Object -ComObject WScript.Shell $shortcut = $wsh.CreateShortcut((Join-Path $startupFolder 'Creed Print Agent.lnk')) $shortcut.TargetPath = "$env:WINDIR\System32\wscript.exe" $shortcut.Arguments = ""$agentFolder\run-hidden.vbs"" $shortcut.WorkingDirectory = $agentFolder $shortcut.Save() Start-Process "$env:WINDIR\System32\wscript.exe" -ArgumentList ""$agentFolder\run-hidden.vbs""
At line:1 char:36
+ $agentFolder = (Get-Location).Path $startupFolder = [Environment]::Ge ...
+                                    ~~~~~~~~~~~~~~
Unexpected token '$startupFolder' in expression or statement.
At line:1 char:93
+ ... $startupFolder = [Environment]::GetFolderPath('Startup') $wsh = New-O ...
+                                                              ~~~~
Unexpected token '$wsh' in expression or statement.
    + CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordException
    + FullyQualifiedErrorId : UnexpectedToken

PS D:\print-agent>
