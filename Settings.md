# dnaspider.exe Settings
## C:\dna\se.txt
`ShowSettings: 0`
<br>`ShowIntro: 0`
<br>`ShowStrand: 1`
<br>`ClearStrandKey: 19`
<br>`MultiStrand: 1`
<br>`ShowMultiStrand: 1`
<br>`ShowOuts: 0`
<br>`OutsTemplate: strand: `
<br>`OutTabs: 1`
<br>`Database: C:\dna\db.txt`
<br>`CtrlScanOnlyMode: 1`
<br>`RSHIFT+CtrlKey_ToggleCtrlScanOnlyMode: 0`
<br>`CtrlKey: 163`
<br>`StrandLengthMode: 0`
<br>`StrandLength: 3`
<br>`CloseCtrlMode: 1`
<br>`RSHIFT+CtrlKey_ToggleCloseCtrlMode: 0`
<br>`CloseCtrlSpacer: 115`
<br>`RepeatKey: 145`
<br>`AutoBs_RepeatKey: 0`
<br>`RgbScaleLayout: 1.00`
<br>`Frequency: 150`
<br>`Ignore_0-9: 1`
<br>`Ignore_A-Z: 0`
<br>`Ignore_Arrows: 1`
<br>`Ignore_Backslash: 1`
<br>`Ignore_Caps: 1`
<br>`Ignore_Comma: 1`
<br>`Ignore_Enter: 1`
<br>`Ignore_Equal: 1`
<br>`Ignore_Esc: 1`
<br>`Ignore_F1-F12: 0`
<br>`Ignore_Forwardslash: 1`
<br>`Ignore_GraveAccent: 1`
<br>`Ignore_LAlt: 1`
<br>`Ignore_LBracket: 1`
<br>`Ignore_LCtrl: 1`
<br>`Ignore_LShift: 1`
<br>`Ignore_Menu: 1`
<br>`Ignore_Minus: 1`
<br>`Ignore_NumPad: 1`
<br>`Ignore_Period: 1`
<br>`Ignore_Quote: 1`
<br>`Ignore_RAlt: 1`
<br>`Ignore_RBracket: 1`
<br>`Ignore_RCtrl: 1`
<br>`Ignore_RShift: 1`
<br>`Ignore_Semicolon: 1`
<br>`Ignore_Space: 0`
<br>`Ignore_Tab: 1`
<br>`StartHidden: 0`
<br>`ClearStrandAfterStockCtrls: 1`
<br>`SlightPauseInBetweenConnects: 1`
<br>`CommaSleep: 150`
<br>`StockInterfaceControls: 1`
<br>`AutoBs_EscComma: 1`
<br>`AutoBs_EscEqual: 1`
<br>`BackslashLogicals: 0`
<br>`AutoBs_EscH: 1`
<br>`SeHotReload_CtrlS: 1`
<br>`SeDbClearStrand_CtrlS: 1`
<br>`Assume: 0`
<br>`Unicode: 1`
<br>`Editor: Notepad`
<br>`Editor1: Visual Studio Code`
<br>`Exit_EscX: 1`
## Explained
Setting | Value | Description
--- | --- | ---
`ShowSettings:` | <span title="false">`0`</span> | Show current settings (c:/dna/se.txt) after running <span title="RIGHT_CTRL S E">`<se`</span>.
`ShowIntro:` | <span title="false">`0`</span> | Show beginner intro text when program starts.
`ShowStrand:` | <span title="false">`0`</span> | Show <a href="https://github.com/dnaspider/dna/wiki/Input-map" title="===dnaspider.exe====&#13;strand: i&#13;strand: in&#13;strand: inp&#13;strand: inpu&#13;strand: input">⌨ input strand</a>.
`ClearStrandKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration&#13;19: PAUSE_BREAK key">`19`</a></strong>  | PAUSE_BREAK: Reset strand <br>LEFT_SHIFT + PAUSE_BREAK: Clear strand
`MultiStrand:` | <span title="true">`1`</span> | Run multiple input strands <br><strong>`CloseCtrlMode: 1`</strong>
`ShowMultiStrand:` | <span title="true">`1`</span> | Show multi strand input output messages
`ShowOuts:` | <span title="false">`0`</span> | Show ⌨ output messages. Debug.
`OutsTemplate:` | `strand: ` | Template text before ⌨ input strand.
`OutTabs:` | <span title="true">`1`</span> | Show TAB in output messages.
`Database:` | <span title="Cloud option&#13;&#13;C:\Users\USER_NAME\OneDrive\dna\db.txt">`C:\dna\db.txt`</span> | Db.txt location, extension.
`CtrlKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`163`</a></strong> | Press <a title="163: ⌨ RIGHT_CTRL key">`CtrlKey`</a> to Toggle <a title="CtrlKey input">`<`</a>.<br>LEFT_SHIFT + CtrlKey: `strand: <`
`CtrlScanOnlyMode:` | <span title="true">`1`</span> | If set to <span title="true">`1`</span>, Ignore input strand unless <a title="163: RIGHT_CTRL key">`CtrlKey`</a> is pressed first.
<span title="RIGHT_SHIFT + CtrlKey: 163">`RSHIFT+CtrlKey_ToggleCtrlScanOnlyMode:`</span> | <span title="false">`0`</span> | Toggles `CtrlScanOnlyMode`
`StrandLengthMode:` | <span title="true">`1`</span> | Auto scan <a title="C:\dna\db.txt">`Database`</a> if the input strand length equals <a title="3">`StrandLength`</a> and does not start with <a title="CtrlKey input">`<`</a>. Use `CloseCtrlMode: 1` to manually scan.
`StrandLength:` | `3` | `StrandLenghthMode` option.
`CloseCtrlMode:` | <span title="true">`1`</span> | `CtrlKey` or `COMMA + ESC` to manually scan c:/dna/db.txt.
<span title="RIGHT_SHIFT + CtrlKey: 163">`RSHIFT+CtrlKey_ToggleCloseCtrlMode:`</span> | <span title="false">`0`</span> | Toggles `CloseCtrlMode`
`CloseCtrlSpacer:` | <span title="ms">`115`</span> | `CloseCtrlMode: 1` `CtrlKey` `CloseCtrlSpacer` (115 milliseconds).
`RepeatKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`145`</a></strong> | Press `RepeatKey` or `EQUAL + ESC` to repeat. <br>145: `SCROLL_LOCK` key.
`AutoBs_RepeatKey:` | <span title="false">`0`</span> | If <span title="true">`AutoBs_RepeatKey: 1`</span>, auto press BACKSPACE once right after <span title="RepeatKey: 145 &#13;Pause_Break">`RepeatKey`</span> is pressed.
`RgbScaleLayout:` | <a title='100%&#13;&#13;Desktop -> Display settings -> Scale and layout -> 100%'>`1.00`</a> | Setting for <span title="R + ESC">`<rgb:>`</span>
`Frequency:` | <a title="ms">`150`</a> | Input frequency
`Ignore_0-9:` | <span title="true">`1`</span> | Ignore 0-9 input
`Ignore_A-Z:` | <span title="true">`1`</span> | Ignore A-Z input
`Ignore_Arrows:` | <span title="true">`1`</span> | Ignore LEFT UP RIGHT DOWN input
`Ignore_Backslash:` | <span title="true">`1`</span> | Ignore \ input
`Ignore_Caps:` | <span title="true">`1`</span> | Ignore CAPS_LOCK input
`Ignore_Comma:` | <span title="true">`1`</span> | Ignore , input
`Ignore_Enter:` | <span title="true">`1`</span> | Ignore ENTER input
`Ignore_Equal:` | <span title="true">`1`</span> | Ignore = input
`Ignore_Esc:` | <span title="true">`1`</span> | Ignore ESC input
`Ignore_F1-F12:` | <span title="true">`1`</span> | Ignore F1 - F12 input
`Ignore_Forwardslash:` | <span title="true">`1`</span> | Ignore / input
`Ignore_GraveAccent:` | <span title="true">`1`</span> | Ignore ` input
`Ignore_LAlt:` | <span title="true">`1`</span> | Ignore LEFT_ALT input
`Ignore_LBracket:` | <span title="true">`1`</span> | Ignore [ input
`Ignore_LCtrl:` | <span title="true">`1`</span> | Ignore LEFT_CTRL input
`Ignore_LShift:` | <span title="true">`1`</span> | Ignore LEFT_SHIFT input
`Ignore_Menu:` | <span title="true">`1`</span> | Ignore MENU key input
`Ignore_Minus:` | <span title="true">`1`</span> | Ignore - input
`Ignore_NumPad:` | <span title="true">`1`</span> | Ignore NUM_PAD input
`Ignore_Period:` | <span title="true">`1`</span> | Ignore . input
`Ignore_Quote:` | <span title="true">`1`</span> | Ignore ' input
`Ignore_RAlt:` | <span title="true">`1`</span> | Ignore RIGHT_ALT input
`Ignore_RBracket:` | <span title="true">`1`</span> | Ignore ] input
`Ignore_RCtrl:` | <span title="true">`1`</span> | Ignore RIGHT_CTRL input
`Ignore_RShift:` | <span title="true">`1`</span> | Ignore RIGHT_SHIFT input
`Ignore_Semicolon:` | <span title="true">`1`</span> | Ignore ; input
`Ignore_Space:` | <span title="true">`1`</span> | Ignore SPACE_BAR input
`Ignore_Tab:` | <span title="true">`1`</span> | Ignore TAB key input
`StartHidden:` | <span title="false">`0`</span> | Hide dnaspider.exe on start.
`ClearStrandAfterStockCtrls:` | <span title="true">`1`</span> | Auto clear input strand after <span title="S E">`se`</span> <span title="D B">`db`</span> <span title="RIGHT_CTRL S E">`<se`</span> <span title="RIGHT_CTRL D B">`<db`</span>.
`SlightPauseInBetweenConnects:` | <span title="true">`1`</span> | 150ms pause.
`AutoBs_EscComma:` | <span title="true">`1`</span> | Auto press backspace once right after `COMMA + ESC` is pressed (`<` or <span title="CloseCtrlMode: 1">`>`</span>).
`AutoBs_EscEqual:` | <span title="true">`1`</span> | Auto press backspace once right after `EQUAL + ESC` is pressed (Repeat).
`BackslashLogicals:` | <span title="false">`0`</span> | <span title="BackslashLogicals: 0">`<ifcb:a\|b\|c>`</span> vs. <span title="BackslashLogicals: 1">`<ifcb:a\\|b\\|c>`</span> (If <span title="true">`1`</span> use <span title="AND">`\&`</span> or <span title="OR">`\\|`</span>)
`AutoBs_EscH:` | <span title="true">`1`</span> | Auto press backspace once right after `H + ESC` is pressed (Toggle visibility).
`CommaSleep:` | `150` | `<,>` 150ms sleep.
`StockInterfaceControls:` | <span title="true">`1`</span> | If <span title="True">`StockInterfaceControls: 1`</span>, enable stock controls:<br><span title="RIGHT_CTRL O D B">`<odb`</span>  Open database<br><span title="RIGHT_CTRL O S E">`<ose`</span>  Open settings<br><span title="RIGHT_CTRL X Y">`<xy`</span>  Print `<xy:>`<br><span title="RIGHT_CTRL S E">`<se`</span>  Load Settings<br><span title="RIGHT_CTRL S SPACE S">`<s s`</span>  Toggle `ShowStrand:`<br><span title="RIGHT_CTRL S SPACE O">`<s o`</span>  Toggle `ShowOuts:`<br><span title="RIGHT_CTRL Q SPACE S">`<q s`</span>  Toggle `<` scan only `CtrlScanOnlyMode:`<br><span title="RIGHT_CTRL C SPACE Q">`<c q`</span>  Toggle `CloseCtrlMode:`<br><span title="RIGHT_CTRL Q SPACE K">`<q k`</span>  Change `<` key `CtrlKey:`<br><span title="RIGHT_CTRL S SPACE L M">`<s lm`</span>  Toggle `StrandLengthMode:`<br><span title="RIGHT_CTRL S SPACE L E">`<s le`</span> Change `StrandLength:`<br><span title="RIGHT_CTRL R SPACE E">`<r e`</span>  Change `RepeatKey:`<br><span title="RIGHT_CTRL D SPACE B">`<d b`</span>  Change `Database:`<br>Hold `RIGHT_CTRL` `LEFT_CTRL` or `ESC` on startup:  Change `<` key<br>Hold `O` on startup:  `ShowStrand: 1` `ShowOuts: 1`<hr>If <span title="false">`StockInterfaceControls: 0`</span>, stock controls will disable.<br>Manually add the options below to db.txt to override the stock controls:<pre>`<odb:<'open database><winr:>C:\Users\dnaspider\OneDrive\dna\db.txt<enter>`<br>`<ose:<'open settings><winr:>C:\dna\se.txt<enter>`<br>`<se:<'update settings><se>`<br>`<winr:><win>r<win-><,>`</pre>Also use `P + ESC` instead of <span title="RIGHT_CTRL X Y">`<xy`</span> to print `<xy:>`.
`SeHotReload_CtrlS:` |  <span title="true">`1`</span> | If in se.txt via Notepad or VSCode and pressed `LEFT_CTRL + S` on the keyboard, auto reload se.txt. <br><br>Note: The window title must read `se.txt - Notepad` or `se.txt - Visual Studio Code` for `LEFT_CTRL + S`.
`SeDbClearStrand_CtrlS:` |  <span title="true">`1`</span> | If in se.txt or db.txt via Notepad or VSCode and pressed `LEFT_CTRL + S`, auto clear input strand.
`Assume:` | <span title="true">`1`</span> | Assume will be writing error free code in db.txt.
`Unicode:` | <span title="true">`1`</span> | If false, output ASCII text only
`Editor:` | `Notepad` | `SeHotReload_CtrlS: 1`<br>`SeDbClearStrand_CtrlS: 1`
`Editor1:` | `Visual Studio Code` | `SeHotReload_CtrlS: 1`<br>`SeDbClearStrand_CtrlS: 1`
`Exit_EscX:` | <span title="true">`1`</span> | Press `X + ESC` to exit.
## 🐱‍👤 Note
To reset se.txt and db.txt, delete c:/dna folder then restart dnaspider.exe and press 1.
<br><br>If settings se.txt does not auto create it must be created manually. 
<br><br>To create se.txt, right click in c:/ root, new folder -> named dna, and in the dna folder, right click, new, text document -> named <strong>se.txt</strong>.
<br><br>Might have to adjust a setting to show file name extensions before saving:
<br><strong>WIN + E, CTRL + F1, view, check: file name extensions</strong>.
<br><br>Copy <a href="#" title="Go to top">settings</a> from above to se.txt, save, then start dnaspider.exe.
<br><br>To ignore a setting, put a space before it.
<br><br>Press <span title="RIGHT_CTRL S E">`<se`</span> to update dnaspider.exe with c:/dna/se.txt settings.