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
<br>`CloseCtrlMode: 1`
<br>`CloseCtrlModeStrict: 1`
<br>`StrandLengthMode: 0`
<br>`StrandLength: 3`
<br>`RepeatKey: 145`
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
<br>`StartHidden: 0`
<br>`ClearStrandAfterStockCtrls: 1`
<br>`SlightPauseInBetweenConnects: 1`
<br>`EscCommaAutoBs: 1`
## Explained
Setting | Value | Description
--- | --- | ---
`ShowSettings:` | `0` | Show current settings (se.txt) when program starts
`ShowIntro:` | `0` | Show intro text when program starts
`ShowStrand:` | `0` | Show input keys when pressed
`ShowOuts:` | `0` | Show output messages
`OutsTemplate:` | `strand: ` | Static
`Database:` | `C:\dna\db.txt` | e.g., C:\Users\dnaspider\OneDrive\dna\db.txt
`CtrlScanOnlyMode:` | `1` | If set to true `1`, Ignore input unless `CtrlKey` is pressed. <br>Input must start with `<`
`CtrlKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`163`</a></strong> | Press `CtrlKey` to Toggle `<`<br>163: RCtrl key
`CloseCtrlMode:` | `1` | Press `CtrlKey` to Toggle `<` <strong>`>`</strong><br>Standard and automatic db scan<br>`i>o` `i:o` `i-o`
`CloseCtrlModeStrict` | `1` | Strict CloseCtrlMode<br>Will not scan db unless strand is closed<br>`i>o`
`StrandLengthMode:` | `0` | If true, the input can only be StrandLenths' value. <br>Excluding input that start with `<`
`StrandLength:` | `3` | Value for StrandLenghthMode. <br>Hard coded length of inputs to cycle through
`RepeatKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`145`</a></strong> | Press RepeatKey to repeat cached shortcut. <br>145: Scroll lock key
`Frequency:` | `150` | Input frequency<br>Default: 150
`Ignore_A-Z:` | `0` | Ignore a-z input
`Ignore_0-9:` | `0` | Ignore 0-9 input
`Ignore_F1-F12:` | `1` | Ignore F1-F12 input
`Ignore_Arrows:` | `1` | Ignore Left Up Right Down input
`Ignore_Esc:` | `1` | Ignore Escape input
`Ignore_Space:` | `0` | Ignore Space input
`Ignore_Tab:` | `1` | Ignore Tab input
`Ignore_Enter:` | `1` | Ignore Enter input
`Ignore_Caps:` | `1` | Ignore Caps Lock input
`Ignore_LShift:` | `1` | Ignore Left Shift input
`Ignore_RShift:` | `1` | Ignore Right Shift input
`Ignore_LAlt:` | `1` | Ignore Left Alt input
`Ignore_RAlt:` | `1` | Ignore Right Alt input
`Ignore_LCtrl:` | `1` | Ignore Left Ctrl input
`Ignore_RCtrl:` | `1` | Ignore Right Ctrl input
`StartHidden:` | `0` | Auto hide program when started
`ClearStrandAfterStockCtrls:` | `1` | Auto clears strand after `se` `db` `<se` `<db`
`SlightPauseInBetweenConnects:` | `1` | Add 150ms pause in between connects
`EscCommaAutoBs:` | `1` | Immediately backspace comma when Esc + Comma is pressed
## 🐱‍👤 Note
If settings se.txt does not auto create it must be created manually. 
<br><br>To create se.txt, right click in c:/ root, new folder -> named dna, and in the dna folder, right click, new, text document -> named <strong>se.txt</strong>
Might have to adjust a setting to show file name extensions before saving:
<br><strong>win+e, ctrl+f1, view, check: file name extensions</strong>
<br><br>Copy values to se.txt, save, then start dnaspider.exe
<br><br>Press `<se` to update saved settings.