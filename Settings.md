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
<br>`Assume: 0`
<br>`Editor: Notepad`
<br>`Editor1: Visual Studio Code`
<br>`Exit_EscX: 1`
## Explained
Setting | Value | Description
--- | --- | ---
`ShowSettings:` | <a title="false">`0`</a> | Show current settings (c:/dna/se.txt) after running <span title="RIGHT_CTRL S E">`<se`</span>.
`ShowIntro:` | <a title="false">`0`</a> | Show intro text when program starts.
`ShowStrand:` | <a title="false">`0`</a> | Show dnaspider.exe <a href="https://github.com/dnaspider/dna/wiki/Input-map" title="===dnaspider.exe====&#13;strand: i&#13;strand: in&#13;strand: inp&#13;strand: inpu&#13;strand: input">input strand</a>.
`ShowOuts:` | <a title="false">`0`</a> | Show output messages. Debug.
`OutsTemplate:` | `strand: ` | Template text before input strand.
`Database:` | `C:\dna\db.txt` | Change to C:\Users\USER_NAME\OneDrive\dna\db.txt to store on your cloud.
`CtrlScanOnlyMode:` | <a title="true">`1`</a> | If set to <a title="true">`1`</a>, Ignore input strand unless <a title="163: RIGHT_CTRL key">`CtrlKey`</a> is pressed first.
`CtrlKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`163`</a></strong> | Press <a title="163: RIGHT_CTRL key">`CtrlKey`</a> to Toggle <a title="CtrlKey input">`<`</a>.
`StrandLengthMode:` | <a title="true">`1`</a> | Auto scan <a title="C:\dna\db.txt">`Database`</a> if the input strands length equals <a title="3">`StrandLenth`</a> and does not start with <a title="CtrlKey input">`<`</a>. Use `CloseCtrlMode: 1` to manually scan.
`StrandLength:` | `3` | `StrandLenghthMode` option.
`CloseCtrlMode:` | <a title="true">`1`</a> | `CtrlKey` or `COMMA + ESC` to manually scan c:/dna/db.txt.
`RepeatKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`145`</a></strong> | Press `RepeatKey` or `EQUAL + ESC` to repeat. <br>145: `SCROLL_LOCK` key.
`AutoBs_RepeatKey:` | <a title="false">`0`</a> | If <span title="true">`AutoBs_RepeatKey: 1`</span>, auto press BACKSPACE once right after <span title="RepeatKey: 145 &#13;Pause_Break">`RepeatKey`</span> is pressed.
`Frequency:` | <a title="ms">`150`</a> | Input frequency
`Ignore_A-Z:` | <a title="false">`0`</a> | Ignore A-Z input
`Ignore_0-9:` | <a title="false">`0`</a> | Ignore 0-9 input
`Ignore_F1-F12:` | <a title="true">`1`</a> | Ignore F1-F12 input
`Ignore_Arrows:` | <a title="true">`1`</a> | Ignore LEFT UP RIGHT DOWN input
`Ignore_Esc:` | <a title="true">`1`</a> | Ignore ESCAPE input
`Ignore_Space:` | <a title="false">`0`</a> | Ignore SPACE input
`Ignore_Tab:` | <a title="true">`1`</a> | Ignore TAB input
`Ignore_Enter:` | <a title="true">`1`</a> | Ignore ENTER input
`Ignore_Caps:` | <a title="true">`1`</a> | Ignore CAPS_LOCK input
`Ignore_LShift:` | <a title="true">`1`</a> | Ignore LEFT_SHIFT input
`Ignore_RShift:` | <a title="true">`1`</a> | Ignore RIGHT_SHIFT input
`Ignore_LAlt:` | <a title="true">`1`</a> | Ignore LEFT_ALT input
`Ignore_RAlt:` | <a title="true">`1`</a> | Ignore RIGHT_ALT input
`Ignore_LCtrl:` | <a title="true">`1`</a> | Ignore LEFT_CTRL input
`Ignore_RCtrl:` | <a title="true">`1`</a> | Ignore RIGHT_CTRL input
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
`Ignore_Menu:` | <a title="true">`1`</a> | Ignore MENU key input
`Ignore_NumPad:` | <a title="true">`1`</a> | Ignore NUMBER_PAD input
`StartHidden:` | <a title="false">`0`</a> | Hide dnaspider.exe on start.
`ClearStrandAfterStockCtrls:` | <a title="true">`1`</a> | Auto clear input strand after <span title="S E">`se`</span> <span title="D B">`db`</span> <span title="RIGHT_CTRL S E">`<se`</span> <span title="RIGHT_CTRL D B">`<db`</span>.
`SlightPauseInBetweenConnects:` | <a title="true">`1`</a> | 150ms pause.
`AutoBs_EscComma:` | <a title="true">`1`</a> | Auto press backspace once right after `COMMA + ESC` is pressed (`<` or <span title="CloseCtrlMode: 1">`>`</span>).
`AutoBs_EscEqual:` | <a title="true">`1`</a> | Auto press backspace once right after `EQUAL + ESC` is pressed (Repeat).
`AutoBs_EscH:` | <a title="true">`1`</a> | Auto press backspace once right after `H + ESC` is pressed (Toggle visibility).
`CommaSleep:` | 150 | `<,>` 150ms sleep.
`StockInterfaceControls:` | <a title="true">`1`</a> | If <span title="True">`StockInterfaceControls: 1`</span>, enable stock controls:<br><span title="RIGHT_CTRL O D B">`<odb`</span>  Open database<br><span title="RIGHT_CTRL O S E">`<ose`</span>  Open settings<br><span title="RIGHT_CTRL X Y">`<xy`</span>  Print `<xy:>`<br><span title="RIGHT_CTRL S E">`<se`</span>  Load Settings<br><span title="RIGHT_CTRL S SPACE S">`<s s`</span>  Toggle `ShowStrand:`<br><span title="RIGHT_CTRL S SPACE O">`<s o`</span>  Toggle `ShowOuts:`<br><span title="RIGHT_CTRL Q SPACE S">`<q s`</span>  Toggle `<` scan only `CtrlScanOnlyMode:`<br><span title="RIGHT_CTRL C SPACE Q">`<c q`</span>  Toggle `CloseCtrlMode:`<br><span title="RIGHT_CTRL Q SPACE K">`<q k`</span>  Change `<` key `CtrlKey:`<br><span title="RIGHT_CTRL S SPACE L M">`<s lm`</span>  Toggle `StrandLengthMode:`<br><span title="RIGHT_CTRL S SPACE L E">`<s le`</span> Change `StrandLength:`<br><span title="RIGHT_CTRL R SPACE E">`<r e`</span>  Change `RepeatKey:`<br><span title="RIGHT_CTRL D SPACE B">`<d b`</span>  Change `Database:`<br>Hold `RIGHT_CTRL` `LEFT_CTRL` or `ESC` on startup:  Change `<` key<br>Hold `O` on startup:  `ShowStrand: 1` `ShowOuts: 1`<hr>If <span title="false">`StockInterfaceControls: 0`</span>, stock controls will disable.<br>Manually add the options below to db.txt to override the stock controls:<pre>`<odb:<'open database><winr:>C:\Users\dnaspider\OneDrive\dna\db.txt<enter>`<br>`<ose:<'open settings><winr:>C:\dna\se.txt<enter>`<br>`<se:<'update settings><se>`<br>`<winr:><win>r<win-><,>`</pre>Also use `P + ESC` instead of <span title="RIGHT_CTRL X Y">`<xy`</span> to print `<xy:>`.
`SeHotReload_CtrlS:` |  <a title="true">`1`</a> | If in se.txt via Notepad or VSCode, and press `LEFT_CTRL + S` on the keyboard, auto reload se.txt. Note: The window title must read `se.txt - Notepad` or `se.txt - Visual Studio Code` for `LEFT_CTRL + S`.
`SeDbClearStrand_CtrlS:` |  <a title="true">`1`</a> | If in se.txt or db.txt via Notepad or VSCode and pressed `LEFT_CTRL + S`, auto clear input strand.
`Assume:` | <a title="false">`0`</a> | Non strict mode.
`Editor:` | `Notepad` | `SeHotReload_CtrlS: 1`<br>`SeDbClearStrand_CtrlS: 1`
`Editor1:` | `Visual Studio Code` | `SeHotReload_CtrlS: 1`<br>`SeDbClearStrand_CtrlS: 1`
`Exit_EscX:` | <a title="true">`1`</a> | Press `X + ESC` to exit.
## 🐱‍👤 Note
To reset se.txt and db.txt, delete c:/dna folder then restart dnaspider.exe and press 1.
<br><br>If settings se.txt does not auto create it must be created manually. 
<br><br>To create se.txt, right click in c:/ root, new folder -> named dna, and in the dna folder, right click, new, text document -> named <strong>se.txt</strong>.
<br><br>Might have to adjust a setting to show file name extensions before saving:
<br><strong>WIN + E, CTRL + F1, view, check: file name extensions</strong>.
<br><br>Copy <a href="#" title="Go to top">settings</a> from above to se.txt, save, then start dnaspider.exe.
<br><br>Press <span title="RIGHT_CTRL S E">`<se`</span> to update dnaspider.exe with c:/dna/se.txt settings.