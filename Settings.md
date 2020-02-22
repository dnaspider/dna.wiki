# dnaspider.exe Settings
## C:\dna\se.txt
`ShowSettings: 0`
<br>`ShowIntro: 0`
<br>`ShowStrand: 1`
<br>`ShowOuts: 0`
<br>`OutsTemplate: strand: `
<br>`Database: C:\dna\db.txt`
<br>`CtrlScanOnlyMode: 1`
<br>`CtrlKey: 163`
<br>`StrandLengthMode: 0`
<br>`StrandLength: 3`
<br>`CloseCtrlMode: 1`
<br>`RepeatKey: 145`
<br>`AutoBs_RepeatKey: 0`
<br>`Frequency: 150`
<br>`Ignore_A-Z: 0`
<br>`Ignore_0-9: 0`
<br>`Ignore_F1-F12: 1`
<br>`Ignore_Arrows: 1`
<br>`Ignore_Esc: 1`
<br>`Ignore_Space: 0`
<br>`Ignore_Tab: 1`
<br>`Ignore_Enter: 1`
<br>`Ignore_Caps: 1`
<br>`Ignore_LShift: 1`
<br>`Ignore_RShift: 1`
<br>`Ignore_LAlt: 1`
<br>`Ignore_RAlt: 1`
<br>`Ignore_LCtrl: 1`
<br>`Ignore_RCtrl: 1`
<br>`Ignore_GraveAccent: 1`
<br>`Ignore_Minus: 1`
<br>`Ignore_Equal: 1`
<br>`Ignore_LBracket: 1`
<br>`Ignore_RBracket: 1`
<br>`Ignore_Backslash: 1`
<br>`Ignore_Semicolon: 1`
<br>`Ignore_Quote: 1`
<br>`Ignore_Comma: 1`
<br>`Ignore_Period: 1`
<br>`Ignore_Forwardslash: 1`
<br>`Ignore_Menu: 1`
<br>`Ignore_NumPad: 1`
<br>`StartHidden: 0`
<br>`ClearStrandAfterStockCtrls: 1`
<br>`SlightPauseInBetweenConnects: 1`
<br>`CommaSleep: 150`
<br>`StockInterfaceControls: 1`
<br>`AutoBs_EscComma: 1`
<br>`AutoBs_EscEqual: 1`
<br>`AutoBs_EscH: 1`
<br>`SeHotReload_CtrlS: 1`
<br>`SeDbClearStrand_CtrlS: 1`
<br>`Exit_EscX: 1`
## Explained
Setting | Value | Description
--- | --- | ---
`ShowSettings:` | <a title="false">`0`</a> | Show current settings (se.txt) `<se`
`ShowIntro:` | <a title="false">`0`</a> | Show intro text when program starts
`ShowStrand:` | <a title="false">`0`</a> | Show input keys when pressed
`ShowOuts:` | <a title="false">`0`</a> | Show output messages
`OutsTemplate:` | <a title="Erase to clear">`strand: `</a> | Template text before input keys
`Database:` | `C:\dna\db.txt` | e.g., C:\Users\dnaspider\OneDrive\dna\db.txt
`CtrlScanOnlyMode:` | <a title="true">`1`</a> | If set to <a title="true">`1`</a>, Ignore input unless <a title="163: Right Ctrl key">`CtrlKey`</a> is pressed
`CtrlKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`163`</a></strong> | Press <a title="163: Right Ctrl key">`CtrlKey`</a> to Toggle <a title="CtrlKey input">`<`</a>
`StrandLengthMode:` | <a title="true">`1`</a> | Auto scan <a title="C:\dna\db.txt">`Database`</a> if the strands length equals <a title="3">`StrandLenth`</a> and does not start with <a title="CtrlKey input">`<`</a>
`StrandLength:` | `3` | Value for `StrandLenghthMode`
`CloseCtrlMode:` | <a title="true">`1`</a> | `CtrlKey` or `Esc + Comma` to manually scan `Database` <br> <a title="i>o&#013;Input CtrlKey Output&#013;db.txt e.g., test>123&#013;Input/strand: t e s t CtrlKey&#013;Output: 123">`i>o`</a> `i:o` `i-o` `i:>o` `i->o` <a title="e.g., <test:>123&#013;CtrlKey t e s t CtrlKey">`<i:>o`</a> <a title="e.g., <test->123&#013;CtrlKey t e s t CtrlKey">`<i->o`</a> &nbsp;
`RepeatKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`145`</a></strong> | Press RepeatKey to repeat cached shortcut <br>145: Scroll lock key
`AutoBs_RepeatKey:` | <a title="false">`0`</a> | If <span title="true">`AutoBs_RepeatKey: 1`</span> auto press backspace once after <span title="RepeatKey: 145 &#13;Pause_Break">`RepeatKey`</span> is pressed
`Frequency:` | <a title="ms">`150`</a> | Input frequency<br>Default: 150
`Ignore_A-Z:` | <a title="false">`0`</a> | Ignore a-z input
`Ignore_0-9:` | <a title="false">`0`</a> | Ignore 0-9 input
`Ignore_F1-F12:` | <a title="true">`1`</a> | Ignore F1-F12 input
`Ignore_Arrows:` | <a title="true">`1`</a> | Ignore Left Up Right Down input
`Ignore_Esc:` | <a title="true">`1`</a> | Ignore Escape input
`Ignore_Space:` | <a title="false">`0`</a> | Ignore Space input
`Ignore_Tab:` | <a title="true">`1`</a> | Ignore Tab input
`Ignore_Enter:` | <a title="true">`1`</a> | Ignore Enter input
`Ignore_Caps:` | <a title="true">`1`</a> | Ignore Caps Lock input
`Ignore_LShift:` | <a title="true">`1`</a> | Ignore Left Shift input
`Ignore_RShift:` | <a title="true">`1`</a> | Ignore Right Shift input
`Ignore_LAlt:` | <a title="true">`1`</a> | Ignore Left Alt input
`Ignore_RAlt:` | <a title="true">`1`</a> | Ignore Right Alt input
`Ignore_LCtrl:` | <a title="true">`1`</a> | Ignore Left Ctrl input
`Ignore_RCtrl:` | <a title="true">`1`</a> | Ignore Right Ctrl input
`Ignore_GraveAccent:` | <a title="true">`1`</a> | Ignore ` input
`Ignore_Minus:` | <a title="true">`1`</a> | Ignore - input
`Ignore_Equal:` | <a title="true">`1`</a> | Ignore = input
`Ignore_LBracket:` | <a title="true">`1`</a> | Ignore [ input
`Ignore_RBracket:` | <a title="true">`1`</a> | Ignore ] input
`Ignore_Backslash:` | <a title="true">`1`</a> | Ignore \ input
`Ignore_Semicolon:` | <a title="true">`1`</a> | Ignore ; input
`Ignore_Quote:` | <a title="true">`1`</a> | Ignore ' input
`Ignore_Comma:` | <a title="true">`1`</a> | Ignore , input
`Ignore_Period:` | <a title="true">`1`</a> | Ignore . input
`Ignore_Forwardslash:` | <a title="true">`1`</a> | Ignore / input
`Ignore_Menu:` | <a title="true">`1`</a> | Ignore Menu key input
`Ignore_NumPad:` | <a title="true">`1`</a> | Ignore Number Pad input
`StartHidden:` | <a title="false">`0`</a> | Auto hide program when started
`ClearStrandAfterStockCtrls:` | <a title="true">`1`</a> | Auto clears strand after `se` `db` `<se` `<db`
`SlightPauseInBetweenConnects:` | <a title="true">`1`</a> | Add 150ms pause in between connects
`AutoBs_EscComma:` | <a title="true">`1`</a> | Immediately backspace comma when `Esc + Comma` is pressed (`strand: <` or `strand: >` for `CloseCtrlMode`)
`AutoBs_EscEqual:` | <a title="true">`1`</a> | Auto press backspace after <span title="Escape + Equal">`Esc + Equal`</span> is pressed (Repeat)
`AutoBs_EscH:` | <a title="true">`1`</a> | Auto press backspace after `Esc + H` is pressed (Toggle visibility)
`CommaSleep:` | 150 | `<,>` 150ms sleep
`StockInterfaceControls:` | <a title="true">`1`</a> | If <span title="True">`StockInterfaceControls: 1`</span>, enable stock controls:<br><span title="Ctrl O D B">`<odb`</span>  Open database<br><span title="Ctrl O S E">`<ose`</span>  Open settings<br><span title="Ctrl X Y">`<xy`</span>  Print `<xy:>`<br><span title="Ctrl S E">`<se`</span>  Load Settings<br><span title="Ctrl S Space S">`<s s`</span>  Toggle `ShowStrand:`<br><span title="Ctrl S Space O">`<s o`</span>  Toggle `ShowOuts:`<br><span title="Ctrl  Q Space S">`<q s`</span>  Toggle `<` scan only `CtrlScanOnlyMode:`<br><span title="Ctrl C Space Q">`<c q`</span>  Toggle `CloseCtrlMode:`<br><span title="Ctrl Q Space K">`<q k`</span>  Change `<` key `CtrlKey:`<br><span title="Ctrl S Space L M">`<s lm`</span>  Toggle `StrandLengthMode:`<br><span title="Ctrl S Space L E">`<s le`</span>  Change `StrandLength:`<br><span title="Ctrl R Space E">`<r e`</span>  Change `RepeatKey:`<br><span title="Ctrl D Space B">`<d b`</span>  Change `Database:`<br>Hold `RCtrl` `LCtrl` or `Esc` on startup:  Change `<` key<br>Hold `O` on startup:  `ShowStrand: 0` `ShowOuts: 0`<hr>If <span title="False">`StockInterfaceControls: 0`</span>, stock controls will disable.<br>Manually add options below to db.txt and only use se.txt interface to toggle values instead:<pre>`<odb:<'open database><winr:>C:\Users\dnaspider\OneDrive\dna\db.txt<enter>`<br>`<ose:<'open settings><winr:>C:\dna\se.txt<enter>`<br>`<se:<'update settings><se>`<br>`<winr:><win>r<win-><,>`</pre>Also use `Esc + P` instead of <span title="Ctrl X Y">`<xy`</span> to print `<xy:>`
`SeHotReload_CtrlS:` |  <a title="true">`1`</a> | If in se.txt via Notepad or VSCode, and press `Left_Ctrl + S` on the keyboard, auto reload se.txt.
`SeDbClearStrand_CtrlS:` |  <a title="true">`1`</a> | If in se.txt or db.txt via Notepad or VSCode, and press `Left_Ctrl + S` auto clear strand.
`Exit_EscX:` | <a title="true">`1`</a> | Exit `Esc + X`
## 🐱‍👤 Note
If settings se.txt does not auto create it must be created manually. 
<br><br>To create se.txt, right click in c:/ root, new folder -> named dna, and in the dna folder, right click, new, text document -> named <strong>se.txt</strong>
<br>Might have to adjust a setting to show file name extensions before saving:
<br><strong>win+e, ctrl+f1, view, check: file name extensions</strong>
<br><br>Copy values to se.txt, save, then start dnaspider.exe
<br><br>Press `<se` to update saved settings.