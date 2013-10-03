## Default settings ##

The default TextPastry.sublime-settings can be found in the package directory:

    Preferences -> Package Settings -> Text Pastry -> Settings - Default
    
Settings files use **JSON** as format and look like this:

```json
{
	"clipboard_strip_newline": true,
	"repeat_words": false,
	"repeat_clipboard": false,
	"history_enabled": true,
	"keep_selection": false
}
```

Those settings can be changed. Best practice would be to overwrite the values in the user specific settings file:

    Preferences -> Package Settings -> Text Pastry -> Settings - User

**Note:** The initial file could be empty. In this case, we can copy the default settings into the user settings and easily 
adjust the values as we like.
