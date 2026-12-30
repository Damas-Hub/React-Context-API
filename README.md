Windows PowerShell 5.1
Copyright (C) Microsoft Corporation. All rights reserved.

PS D:\print-agent> $agentFolder = (Get-Location).Path $startupFolder = [Environment]::GetFolderPath('Startup') $shortcut = (New-Object -ComObject WScript.Shell).CreateShortcut( (Join-Path $startupFolder 'Creed Print Agent.lnk') ) $shortcut.TargetPath = "$env:WINDIR\System32\wscript.exe" $shortcut.Arguments = ""$agentFolder\run-hidden.vbs"" $shortcut.WorkingDirectory = $agentFolder $shortcut.Save() Start-Process "$env:WINDIR\System32\wscript.exe" -ArgumentList ""$agentFolder\run-hidden.vbs""
At line:1 char:36
+ $agentFolder = (Get-Location).Path $startupFolder = [Environment]::Ge ...
+                                    ~~~~~~~~~~~~~~
Unexpected token '$startupFolder' in expression or statement.
At line:1 char:93
+ ... tupFolder = [Environment]::GetFolderPath('Startup') $shortcut = (New- ...
+                                                         ~~~~~~~~~
Unexpected token '$shortcut' in expression or statement.
At line:1 char:212
+ ... Join-Path $startupFolder 'Creed Print Agent.lnk') ) $shortcut.TargetP ...
+                                                         ~~~~~~~~~
Unexpected token '$shortcut' in expression or statement.
At line:1 char:270
+ ... cut.TargetPath = "$env:WINDIR\System32\wscript.exe" $shortcut.Argumen ...
+                                                         ~~~~~~~~~
Unexpected token '$shortcut' in expression or statement.
At line:1 char:294
+ ... pt.exe" $shortcut.Arguments = ""$agentFolder\run-hidden.vbs"" $shortc ...
+                                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Unexpected token '$agentFolder\run-hidden.vbs""' in expression or statement.
At line:1 char:306
+ ... pt.exe" $shortcut.Arguments = ""$agentFolder\run-hidden.vbs"" $shortc ...
+                                                 ~~~~~~~~~~~~~~~~~
Unexpected token '\run-hidden.vbs""' in expression or statement.
    + CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordException
    + FullyQualifiedErrorId : UnexpectedToken

PS D:\print-agent>
