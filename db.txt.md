# Database file: C:\dna\db.txt
Encoding: ANSI
<br>
## db.txt Examples:
`h:ello`
<br>Press `h` in a text area for output (Mode 1) 
<br>
<br>`<h->Hello`
<br>Press `ctrl` `release ctrl` then press `h` (Mode 2)
<br>
<br>`<i:><bs><h->!`
<br>Press `ctrl` `release ctrl` then press `i` (Connect)

## 🐱‍👤 Note
Each line in c:\dna\db.txt is for its own custom shortcut
<br>`h:` `<h->` `<i:>`
<br>Followed by its functionality
<br>`ello` `Hello` `<bs><h->!`
<br>
<br>Keep in mind the setting [`CtrlScanOnlyMode: 0`](https://github.com/dnaspider/dna/wiki/Settings "Settings") has two modes for running shortcuts 
<br>
<br>Mode one:
<br>`h:ello` 
<br>In this mode, all you have to do is press `h` in a text area for output
<br>Strand must be cleared first for this to work. To clear strand press `pause break` or double press `ctrl`
<br>
<br>Mode two:
<br>`<h->Hello` 
<br>In this mode shortcuts must start with a `<`
<br>To initialize mode two you must press `ctrl` first: `strand: <`
<br>
<br>Enable just mode two:
<br>In se.txt, set `CtrlScanOnlyMode` to true `CtrlScanOnlyMode: 1`
<br>
<br>Mode one examples:
<br>`h:ello`
<br>`h>ello`
<br>`h-ello`
<br>
<br>Mode two examples:
<br>`<h:ello`
<br>`<h-ello`
<br>`<h>ello`
<br>
<br>Connectable mode two examples:
<br>`<h:>ello`
<br>`<h->ello`
<br>
<br>Make the connection examples:
<br>`test:<h:>`
<br>`test-<h->`
<br>
<br>There is a mode three which is `StrandLengthMode: 1` `CtrlScanOnlyMode: 0` 
<br>In this mode there is no mode one `:` or `-` so the shortcut is the first three keys `StrandLength: 3` 
<br>Example:
<br>`hello` 
<br>Press `h` `e` `l` for output `lo` 
<br>
<br>Example:
<br>`hello` 
<br>Press `h` `e` `l` for output `lo` 
<br>
<br>Mode four:
<br>`CloseCtrlMode: 1` 
<br>In this mode, scans won't run unless closed. Manually press `ctrl` to close
<br>`strand: <test` <strong>`>`</strong>
<br>
<br>Cheat sheet:
<br>Input `i` Output `o`
<br>`i:o` One button shortcut | `strand: i`
<br>`ii:o` Two button shortcut | `strand: ii`
<br>`i-o` One button shortcut but auto backspace `i` 
<br>`i>o` One button shortcut variant
<br>`i:>o` The `>` is ignored. Same as `i:o`
<br>`i->o` The `>` is ignored. Same as `i-o`
<br>Connect:
<br>`<i:>o` Can also be called with `ctrl` `release ctrl` `i` | `strand: <i`
<br>`<i->o` Connect variant | `strand: <i`
<br>`i:o<i:>` Output will be `oo` | `strand: i`
<br>
<br>When changing se.txt, press `ctrl` `s` `e` or `<se` for settings to take effect without restarting the program

