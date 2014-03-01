## Default settings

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
    "history_max_entries": 100,
    "repeat_preset": true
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

## Settings - Description

### clipboard_strip_newline

Removes whitespaces before insert, the default value is ``true``

### repeat_words

if list of words is smaller then the number of selections, _Text Pastry_ repeats the words by doing this:

```
    while (len(items) < len(sel)): 
        items.extend(items)
```


### repeat_clipboard

has the same effect as ``repeat_words``, but is only used when pasing clipboard data. This will not change the content of your clipboard data. The default value is ``false``


### history_enabled

Enable the history. We can access the History by calling the Text Pastry Menu:

<table>
<tr>
    <td>&nbsp;</td>
    <td>Mac</td>
    <td>Windows / Linux</td>
</tr>
<tr>
    <td>Text Pastry Menu</td>
    <td><strong>CMD + ALT + T</strong></td>
    <td><strong>CTRL + ALT + T</strong></td>
</tr>
</table>


### keep_selection

Keep selection/cursor positions after a _Text Pastry_ operation.


### history_max_entries
_added in 1.3.5_

Maximum History entries that will be kept. History entries are stored in ``Packages/User/TextPastryHistory.settings-sublime``, oldest entries will be purged if maximum was reached. You can clear the history by calling the _Text Pastry_ Menu or by deleting the File. The default value is ``100``.

### repeat_preset
_added in 1.3.6_

repeats the entries of a preset list if you have more selections then entries in the list. Default value is ``true``.