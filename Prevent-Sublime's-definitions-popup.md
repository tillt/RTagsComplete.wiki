Sublime itself has a popup showing definition locations. That one however is mostly free of value for C and C++ and hence disabling it in lieu of RTags' services might be a good idea; 

- Language specific, e.g. C++11

 Make sure a C++ file is currently open and has the input focus. Now use your mouse to open **Sublime Text** -> **Preferences** -> **Settings - Syntax Specific**

```
// These settings override both User and Default settings for the C++ syntax
{
   [...]
    "show_definitions": false,
   [...]
}
```

- Project specific

**Sublime Text** -> **Project** -> **Edit Project**

```
{
  [...]
  "settings" : {
    [...]
    "show_definitions" : false,
    [...]
  },
  [...]
}
```

- Globally

**Sublime Text** -> **Preferences** -> **Settings**

```
{
   [...]
    "show_definitions": false,
   [...]
}
```