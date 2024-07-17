# What is a value viewer

# How to create own plugin
The simplest way to learn it is check a code of existing plugins. Below some tips.
1. Each plugin have to implement one function
   ```
   HWND __stdcall view (HWND hParentWnd, const unsigned char* data, int dataLen, int dataType, TCHAR* outInfo16, TCHAR* outExt16)
   ```
   `hParentWnd` is a dialog window handle.<br>
   `data`, `dataLen` and `dataType` represent a value. `dataType` is one of `SQLITE_TEXT` or `SQLITE_BLOB`. If `dataType` equals to `SQLITE_TEXT` then `data` contains TCHAR/wchar_t-string.<br>
   `outInfo16` is an output string that will be shown in the left bottom corner. Max length is `255`.<br>
   `outExt16` defines a file extension when the value will be saved as a file e.g. `txt`.<br>
2. You can free resources in `int __stdcall close (HWND hPluginWnd)` - function.
3. Plugins have priority (high priority plugins are loaded first). To set the plugin priority use `int __stdcall getPriority ()`. It's recommended to allow to user to change the priority via ini-file.
4. All standard plugins use ini-file to store their settings (often it's only a priority).
   Typical ini-file for `plugin-name` is below (don't forget to provide a section):
   ```
   [plugin-name]
   priority=10
   another-option=ABC
   ```