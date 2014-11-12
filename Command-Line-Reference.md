Comamnd|Arguments|Example|Result
--- | --- | --- | --- | ---
**N** _M_ _P_|**N**: Start number (**required**)<br/>_M_: Increment by this number (_optional_, default: *1*))<br/>_P_: Number of left-padding zeroes (_optional_, default: **0**)|1 1 0|1\|<br />2\|<br />3\|
words **WRD**... |**WRD**: an alphanumeric word.|words lorem ipsum dolor|lorem\|<br/>ipsum\|<br/>dolor\|
range **START** **END** |**START**: the start number<br/>**END**: the end number|range 5 7|5\|<br/>6\|<br/>7\|<br/>5\|<br/>6\|<br/>7\|
uuid \| UUID ||uuid<br/>UUID|bdaf6339-9f2b-41bf-8cc8-b5566e3236c9<br/>B92B7805-3CF5-4F10-96E3-1979BBC4E0C1|






## The Basics
* 1 1 0
* words
* range
* uuid
* p
* pn
* regex / r

## Modify Selections
* search
* find
* add
* reduce / remove / subtract
* filter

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


