### Default settings ###

The default TextPastry.sublime-settings can be found in the package directory:

    Preferences -> Package Settings -> Text Pastry -> Settings - Default
    
They look like this:

```json
{
	"clipboard_strip_newline": true,
	"repeat_words": false,
	"repeat_clipboard": false,
	"history_enabled": true,
	"keep_selection": false
}
```

Those settings can be changed, the best practice is to overwrite the values in the user specific settings file:

    Preferences -> Package Settings -> Text Pastry -> Settings - User

The initial file could be empty, so just copy the block from the default settings file into the user file and 
adjust the values as you like.

Note: Settings files use **JSON**.