Command|Arguments|Example|Result
--- | --- | --- | --- | ---
**N** _M_ _P_|**N**: Start number (**required**)<br/>_M_: Increment by this number (_optional_, default: *1*))<br/>_P_: Number of left-padding zeroes (_optional_, default: **0**)|1 1 0|1\|<br />2\|<br />3\|
words **WRD**... |**WRD**: an alphanumeric word.|words lorem ipsum dolor|lorem\|<br/>ipsum\|<br/>dolor\|
range **START** **END** |**START**: the start number<br/>**END**: the end number|range 5 7|5\|<br/>6\|<br/>7\|<br/>5\|<br/>6\|<br/>7\|
uuid||uuid|bdaf6339-9f2b-41bf-8cc8-b5566e3236c9|
UUID||UUID|DB01499E-F2B4-4926-8C14-7BB97A1F3D81|
p _SEP_|_SEP_: separator (_optional_, default: **any whitespace**)|p|lorem\|<br/>ipsum\|<br/>dolor\|
pn|Same as **p**, but uses newline as separator|pn|lorem\|<br/>ipsum\|<br/>dolor\|
regex **REGEX**|**REGEX**: a regular expression|regex [\W]|(**Note**: if content of clipboard was: this.is#a-test)<hr/>this\|<br/>is\|<br/>a\|<br/>

## Modify Selection

Selection Command|Description
--- | ---
find **REGEX**|Search for **REGEX**, create new selections based on search result.
add **REGEX**|Look for **REGEX**, add matches to the current selection.
remove **REGEX**|Remove **REGEX** from current selection.
split _REGEX_|Split selection. If _REGEX_ is empty, filter by non-word characters (\\W)
filter **REGEX**|Find in current selection, remove everything that doesn't match **REGEX**

## Default Presets
```json
{
    "presets": {
        "days": ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"],
        "months": ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"],
        "letters": ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z"],
        "greek": ["Alpha", "Beta", "Gamma", "Delta", "Epsilon", "Zeta", "Eta", "Theta", "Iota", "Kappa", "Lambda", "Mu", "Nu", "Xi", "Omicron", "Pi", "Rho", "Sigma", "Tau", "Upsilon", "Phi", "Chi", "Psi", "Omega"]
    }
}
```
## Modify Text
Requires the <a href="https://github.com/jdc0589/CaseConversion" target="_blank">Case Conversion plugin</a> by jdc0589.

* snake
* camel
* pascal
* dot
* dash
* cap / caps

## Shell
Experimental, needs setup and further testing
* node
* pyhton
* ruby


