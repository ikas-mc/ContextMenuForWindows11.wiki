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

zh-CN.json

```json

{
  "menuListAdd": "添加",
  "menuListAddTis": "添加菜单",
  "menuListRefresh": "刷新",
  "menuListRefreshTips": "刷新菜单",
  "menuListOpenFolder": "打开文件夹",
  "menuListOpenFolderTips": "打开菜单配置文件夹",
  ...
}
```


### use ai 
https://chat.openai.com/

```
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
Translate the value of json into Xx

```

### Language Json File Name

en-US.json   
https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/available-language-packs-for-windows?view=windows-11

## Add Language And Update Settings

1. App Settings > App Language > Open Folder Button
2. Copy language json to folder
3. App Settings > App Language > Reload Button
4. App Settings > App Language > Select
5. **Restart App**

# Language List

TODO Share translated json

Samples 

[en-US.json](https://github.com/ikas-mc/ContextMenuForWindows11/files/15213121/en-US.json)
[zh-CN.json](https://github.com/ikas-mc/ContextMenuForWindows11/files/15212598/zh-CN.json)

