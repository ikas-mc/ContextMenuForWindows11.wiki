# Add custom languages

export the default language, translate , import , select , restart

current version only UI text is supported

## Export from app

1. App Settings > App Language > Select First (en-US)
2. App Settings > App Language > Export

en-US.json

```json

{
  "commonOk": "Ok",
  "commonCancel": "Cancel",
  "commonWarnning": "Warnning",
  "commonError": "Error",
  "menuListAdd": "Add",
  "menuListAddTis": "Add Menu",
  "menuListRefresh": "Refresh",
  "menuListRefreshTips": "Refresh Menus"
  ...
}

```

## Translate language

### use ai 
https://chat.openai.com/

```json
{
  "commonOk": "Ok",
  "commonCancel": "Cancel",
  "commonWarnning": "Warnning",
  "commonError": "Error",
  "menuListAdd": "Add",
  "menuListAddTis": "Add Menu",
  "menuListRefresh": "Refresh",
  "menuListRefreshTips": "Refresh Menus"
  ...
}
Translate the value of json into xxx (your lang)

```

```json
{
  "menuListAdd": "xxx",
  "menuListAddTis": "xxxxxx",
  "menuListRefresh": "xxx",
  "menuListRefreshTips": "xxx",
  "menuListOpenFolder": "xxx",
  "menuListOpenFolderTips": "xxx",
  ...
}

```
Save as xx-xx.json

### Language Json File Name

en-US.json   
https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/available-language-packs-for-windows?view=windows-11

## Add Language And Update Settings

1. App Settings > App Language> Import Language  or  App Settings > Data > Open Data Folder >Copy language json to folder 
2. App Settings > App Language > Reload Button
3. App Settings > App Language > Select
4. **Restart App**

# Language List

TODO Share translated json

Samples 

[en-US.json](https://github.com/ikas-mc/ContextMenuForWindows11/files/15213121/en-US.json)
[zh-CN.json](https://github.com/ikas-mc/ContextMenuForWindows11/files/15212598/zh-CN.json)

