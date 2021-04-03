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
<br>`DbMultiLineDelimiter: °`
<br>`Settings: C:\dna\se.txt`
<br>`Replacer: 1`
<br>`ReplacerDb: C:\dna\r.txt`
<br>`CtrlScanOnlyMode: 1`
<br>`RSHIFT+CtrlKey_ToggleCtrlScanOnlyMode: 0`
<br>`RSHIFT+CtrlKey_ToggleKeep: 0`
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
<br>`SlightPauseInBetweenConnects: 1`
<br>`CommaSleep: 150`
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
Setting | Value | Description | db.txt | se.txt
--- | --- | --- | --- | ---
`ShowSettings:` | <span title="false">`0`</span> | Show current settings (c:/dna/se.txt) after running <span title="RIGHT_CTRL S E&#13;&#13;db.txt&#13;<se-><se>">`<se>`</span>.
`ShowIntro:` | <span title="false">`0`</span> | Show beginner intro text when program starts.
`ShowStrand:` | <span title="false">`0`</span> | Show <a href="https://github.com/dnaspider/dna/wiki/Input-map" title="===dnaspider.exe====&#13;strand: i&#13;strand: in&#13;strand: inp&#13;strand: inpu&#13;strand: input">⌨ input strand</a>.
`ClearStrandKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration&#13;19: PAUSE_BREAK key">`19`</a></strong>  | PAUSE_BREAK: Reset strand <br>LEFT_SHIFT + PAUSE_BREAK: Clear strand
`MultiStrand:` | <span title="true">`1`</span> | Run multiple input strands <br><strong>`CloseCtrlMode: 1`</strong>
`ShowMultiStrand:` | <span title="true">`1`</span> | Show multi strand input output messages
`ShowOuts:` | <span title="false">`0`</span> | Show ⌨ output messages. Debug.
`OutsTemplate:` | `strand: ` | Template text before ⌨ input strand.
`OutTabs:` | <span title="true">`1`</span> | Show TAB in output messages.
`Database:` | <span title="Cloud option&#13;&#13;C:\Users\USER_NAME\OneDrive\dna\db.txt">`C:\dna\db.txt`</span> | Db.txt location, extension.<br>Use `<db: c:\dna\database.txt>` to switch
`DbMultiLineDelimiter:` | `°`<br><br>1st char only. If `\` then delimiter: `\n`| Db.txt multi-line mode <br><br>Ignore new-line and tab (\n, \t) characters<br><br>Note: If using `{replacer}`, wrap `°var°` with delimiter | `°<test0->`<br>`0`<br><br>`°<test1->`<br>`{test}`<br><br>`°test1°`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | `DbMultiLineDelimiter: °` <br>`Unicode: 1`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`Settings:` | `C:\dna\se.txt` | Settings <br>Use `<se: c:\dna\settings.txt>` to switch
`ReplacerDb:` | `C:\dna\r.txt` | Default: db.txt (For Replacer `{}`) <br>Use `<R: c:\dna\???.txt>` to switch replacer database
`Replacer:` | <span title="true">`1`</span> | Replacer. Use `{}` (Scans `<v:>`) <br><br>`<test-><v: C:\dna\db.txt>{test:}<cb:{test:}>` <br>`test:1`
`CtrlKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`163`</a></strong> | Press <a title="163: ⌨ RIGHT_CTRL key">`CtrlKey`</a> to Toggle <a title="CtrlKey input">`<`</a>.<br>LEFT_SHIFT + CtrlKey: `strand: <`
`CtrlScanOnlyMode:` | <span title="true">`1`</span> | If set to <span title="true">`1`</span>, Ignore input strand unless <a title="163: RIGHT_CTRL key">`CtrlKey`</a> is pressed first.
<span title="RIGHT_SHIFT + CtrlKey: 163">`RSHIFT+CtrlKey_ToggleCtrlScanOnlyMode:`</span> | <span title="false">`0`</span> | Toggles `CtrlScanOnlyMode`
`RSHIFT+CtrlKey_ToggleKeep:` | <span title="true">`1`</span> | If `1`, keep mode(s) active until next `RSHIFT + CtrlKey` press. <br>`0`: Reset back to original mode(s) after run. <br><br>`RSHIFT+CtrlKey_ToggleCtrlScanOnlyMode: 1` <br>`strand:  ` <br><br>`RSHIFT+RCTRL_ToggleCloseCtrlMode: 1` <br>`strand: <`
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
`SlightPauseInBetweenConnects:` | <span title="true">`1`</span> | 150ms pause.
`AutoBs_EscComma:` | <span title="true">`1`</span> | Auto press backspace once right after `COMMA + ESC` is pressed (`<` or <span title="CloseCtrlMode: 1">`>`</span>).
`AutoBs_EscEqual:` | <span title="true">`1`</span> | Auto press backspace once right after `EQUAL + ESC` is pressed (Repeat).
`BackslashLogicals:` | <span title="false">`0`</span> | <span title="BackslashLogicals: 0">`<ifcb:a\|b\|c>`</span> vs. <span title="BackslashLogicals: 1">`<ifcb:a\\|b\\|c>`</span> (If <span title="true">`1`</span> use <span title="AND">`\&`</span> or <span title="OR">`\\|`</span>)
`AutoBs_EscH:` | <span title="true">`1`</span> | Auto press backspace once right after `H + ESC` is pressed (Toggle visibility).
`CommaSleep:` | `150` | `<,>` 150ms sleep.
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
<br><br>To create se.txt, right click in c:/ root, new folder -> named dna, and in the dna folder, right click, new, text document -> named <strong>se.txt</strong>. Requires <span title="WIN + E &#13;CTRL + F1 &#13;View Tab &#13;[✔] File name extensions">`Show file name extensions`</span>.
<br><br>Copy <a href="#" title="Go to top">settings</a> from above to se.txt, save, then start dnaspider.exe.
<br><br>To ignore a setting, put a space before it.
<br><br>Press <span title="RIGHT_CTRL S">`LEFT_CTRL + S`</span> inside `se.txt - Notepad` or `se.txt - Visual Studio Code` to push settings to dnaspider.exe.
<br><br>To setup `SeHotReload_CtrlS: 1`, enable show file name extensions: 
<br><strong>`WIN + E` `CTRL + F1` `View Tab` `[✔] File name extensions`</strong>.