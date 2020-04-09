# Database file: C:\dna\db.txt

### Troubleshooting
To reset db.txt and se.txt, delete dna folder in c:/ drive then open dnaspider.exe and press 1.

If db.txt is saved with <strong>Encoding</strong> other than <strong>ANSI</strong> and the code from the first line failed to run skip the first line in db.txt and start the code on the second.
<br><sub><sub>===db.txt=======</sub></sub>
<br>`Disregard first line`
<br>`h:ello`
<br>`<e->Enjoy`
<br>`<x:><bs><e->`
<br><sup><sup>==============</sup></sup>
<br>Press `CTRL + S` to save db.txt before running.

## db.txt Examples:
`h:ello`
<br>Press `H` in a text area for output (Mode 1) 
<br>
<br>`<e->Enjoy`
<br>Press `RIGHT_CTRL`, release, then press `E` (Mode 2)
<br>
<br>`<x:><bs><e->!`
<br>Press `RIGHT_CTRL`, release, then press `X` (Connect)

## 🐱‍👤 Note
Each line in c:\dna\db.txt is for its own custom shortcut (input)
<br>`h:` `<e->` `<x:>`
<br>
<br>Followed by its functionality (output)
<br>`ello` `Enjoy` `<bs><e->!`
<br>
<br>Keep in mind the setting [`CtrlScanOnlyMode: 0`](https://github.com/dnaspider/dna/wiki/Settings "Settings") has two modes for running shortcuts.
<br>
<br><strong>Mode one:</strong>
<br>`h:ello` 
<br>In this mode, all you have to do is press `H` in a text area for output.
<br>Strand must be cleared first for this to work.
<br>To clear strand press `SHIFT + PAUSE_BREAK`, `BACKSPACE` or double press `RIGHT_CTRL`.
<br>
<br><strong>Mode two:</strong>
<br>`<e->Enjoy` 
<br>In this mode shortcuts must start with a `<`.
<br>To initialize mode two you must press `RIGHT_CTRL` first.
<br><sub><sub>dnaspider.exe</sub></sub>
<br>`strand: <`
<br>
<br><strong>Enable mode two:</strong>
<br>In se.txt, set this mode to true.
<br><sub><sub>se.txt</sub></sub>
<br>`CtrlScanOnlyMode: 1`
<br>
<br><strong>db.txt Mode one options:</strong>
<br>`h:ello`
<br>`h-ello`
<br>`h>ello`
<br>
<br><strong>db.txt Mode two options:</strong>
<br>`<h:ello`
<br>`<h-ello`
<br>`<h>ello`
<br>
<br><strong>db.txt Mode two connect:</strong>
<br>`<h:>ello`
<br>`<h->ello`
<br>`<x-><h:><h->`
<br>
<br><strong>Mode three:</strong>
<br><sub><sub>se.txt</sub></sub>
<br>`StrandLengthMode: 1`
<br>`CtrlScanOnlyMode: 0`
<br>`StrandLength: 3`
<br>
<br>In this mode the shortcut is the first three keys.
<br><sub><sub>db.txt</sub></sub>
<br>`hello`
<br>
<br>Press `h` `e` `l` for output `lo`.
<br>
<br><strong>Mode four:</strong>
<br><sub><sub>se.txt</sub></sub>
<br>`CloseCtrlMode: 1`
<br><sub><sub>db.txt</sub></sub>
<br>`h>ello`
<br><br>Press `H` `RIGHT_CTRL` or `COMMA + ESC` `H` to run.
<br>Press `SCROLL LOCK` to repeat.
<br><sub><sub>dnaspider.exe</sub></sub>
<br>`strand:` `h` <strong>`>`</strong>
<br>
<br><strong>🐱‍👤 Note:</strong>
<br>After changing a setting in <strong>se.txt</strong>, press `RIGHT_CTRL` `S` `E ` or `<se` for settings to take effect without restarting program or press `CTRL + S` if editing se.txt in Notepad or Code. Title must read `se.txt - Notepad` or `Se.txt - Visual Studio Code` for `CTRL + S`.
<br><sub><sub>se.txt</sub></sub>
<br>`strand: <se`
<br>
<br><strong>Repeat</strong>
<br>Press `SCROLL LOCK` to repeat the last ran code.
<br>Repeat will remember the strand if you use `>`.
<br>Example:
<br>`h>ello`
<br>
<br><strong>Cheat sheet:</strong>
<br>Input `i` Output `o`
<br>`i:o` One button shortcut | `strand: i`
<br>`ii:o` Two button shortcut | `strand: ii`
<br>`i-o` One button shortcut with auto backspace `i` 
<br>`i>o` One button shortcut variant | `SCROLL LOCK` Remember `i`
<br>`i:>o` The `>` is ignored. Same as `i:o`
<br>`i->o` The `>` is ignored. Same as `i-o`
<br><strong>Connect:</strong>
<br>`<i:>o` Can also be called with `RIGHT_CTRL` release `RIGHT_CTRL` `I` or `COMMA + ESC` `I` | `strand: <i`
<br>`<i->o` Connect variant | `strand: <i`
<br>`i:o<i:>` Output will be `oo` | `strand: i`
<br>