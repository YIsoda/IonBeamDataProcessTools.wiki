# Command

Try

```powershell
Publish-Module -Path .\ConvertToSimnra\ -NugetAPIKey "GUID" -WhatIf -Verbose
```
then
```powershell
Publish-Module -Path .\ConvertToSimnra\ -NugetAPIKey "GUID" -Verbose
```

# Language settings for .NET SDK

.NET Language is need to set English (if set to Japanese, publish command fail).

[DOTNET_CLI_UI_LANGUAGE - .NET environment variables - .NET CLI | Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-environment-variables#dotnet_cli_ui_language)
```powershell
$env:DOTNET_CLI_UI_LANGUAGE="en_US"
```
cf. https://github.com/PowerShell/PowerShellGetv2/issues/606#issuecomment-1181438568