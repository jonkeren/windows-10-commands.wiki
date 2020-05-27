
Powershell recursively remove some files (also hidden and system) from subdirectories

`Get-ChildItem -File -Include ***.DS_Store** -Recurse | Remove-Item -Force -Verbose`
