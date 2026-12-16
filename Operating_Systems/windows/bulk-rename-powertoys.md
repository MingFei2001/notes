# Bulk Rename with PowerToys
This guide will show you how to use PowerToys to bulk rename files and folders with regex support.

## Installation
Multiple methods are available to install PowerToys. You can download the installer from the official website or use the Windows Package Manager (winget).

For the CLI method, you can use the following command:

```powershell
# To install PowerToys
winget install Microsoft.PowerToys

# To upgrade PowerToys
winget update Microsoft.PowerToys
```

## Bulk Rename

Select the files or folders you want to rename, right-click on them, and select "Rename with PowerRename".

In the Bulk Rename window, you can use regex patterns to rename your files and folders.

| Use Case | Regex | Search |
|----------|-------|-------------|
| Replace All | ^(.+)$ | Replace all characters with the specified string |

Fill in the second text box with the replacement string. 
You can select if the regex applies to whole filename with extension or just the filename. 

![Replacement Shortcut](./assets/powerrename-replacement-shortcut.png)

Hover over the "i" icon to see what replacement shortcut is available.

That's pretty much it!
