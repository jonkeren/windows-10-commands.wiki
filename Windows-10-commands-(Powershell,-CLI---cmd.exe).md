### Powershell recursively remove some files (also hidden and system) from subdirectories:
`Get-ChildItem -File -Include *.DS_Store -Recurse | Remove-Item -Force -Verbose`

### Make all Onedrive files and folders available locally, recursively:
`attrib +p -u /s /d`

### Make all Onedrive files and folders available in the cloud only, recursively:
`attrib -p +u /s /d`