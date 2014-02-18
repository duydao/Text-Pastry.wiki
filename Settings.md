## Default settings ##

The default TextPastry.sublime-settings can be found in the package directory:

    Preferences -> Package Settings -> Text Pastry -> Settings - Default
    
Settings files use **JSON** as format, the default settings file looks like this:

```
{
    "clipboard_strip_newline": true,
    "repeat_words": false,
    "repeat_clipboard": false,
    "history_enabled": true,
    "keep_selection": false
}
```

You can access your personal settings for _Text Pastry_ here:

    Preferences -> Package Settings -> Text Pastry -> Settings - User

Please place the key/value pairs you want to override into your personal settings, e.g.

```
{
    "keep_selection": true
}
```

## Settings - Description ##

``clipboard_strip_newline``

`` repeat_words ``

`` repeat_clipboard ``

`` history_enabled ``

`` keep_selection ``