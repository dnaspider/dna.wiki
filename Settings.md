# dnaspider.exe Settings
## C:\dna\se.txt
`ShowSettings:0`
<br>`ShowIntro:0`
<br>`ShowStrand:0`
<br>`ShowOuts:0`
<br>`CtrlScanOnlyMode:1`
<br>`CtrlKey:163`
<br>`StrandLengthMode:0`
<br>`StrandLength:3`
<br>`RepeatKey:145`
<br>`Frequency:150`
<br>`Ignore_A-Z:0`
<br>`Ignore_0-9:0`
<br>`StartHidden:0`
## Explained
Setting | Value | Description
--- | --- | ---
`ShowSettings:` | `0` | Show current settings (se.txt) when program starts
`ShowIntro:` | `0` | Show intro text when program starts
`ShowStrand:` | `0` | Show input keys when pressed
`ShowOuts:` | `0` | Show output messages
`CtrlScanOnlyMode:` | `1` | If set to true (1), Ignore input unless CtrlKey is pressed. <br>Input must start with &lt;
`CtrlKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`163`</a></strong> | Shimmy input. 163: RCtrl key
`StrandLengthMode:` | `0` | If true, the input can only be StrandLenth's value. <br>Excluding shortcuts that start with &lt;
`StrandLength:` | `3` | Value for StrandLenghthMode. <br>Hard coded length of inputs to cycle through
`RepeatKey:` | <strong><a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">`145`</a></strong> | Press RepeatKey to repeat cached shortcut. <br>145: Scroll lock key
`Frequency:` | `150` | Input frequency. Default 150
`Ignore_A-Z:` | `0` | Ignore a-z input
`Ignore_0-9:` | `0` | Ignore 0-9 input
`StartHidden:` | `0` | Auto hide program when started
## 🐱‍👤 Note
If settings se.txt does not auto create it must be created manually. 
<br><br>To create se.txt, right click in c:/ root, new folder -> named dna, and in the dna folder, right click, new, text document -> named se.txt.
<br><br>Copy values to se.txt, save, then start dnaspider.exe
