# C:\dna\db.txt Database
#### `h:ello`
Press `h` in a text area for output (Mode 1)
#### `<h->Hello`
Press `ctrl`, `release ctrl`, then press `h` (Mode 2)
#### `<i:><bs><h->!`
Connect example. Press `ctrl`, `release ctrl`, then press `i`

* C:\dna\db.txt (Encoding: ANSI)
* Each line in c:\dna\db.txt is for its own custom shortcut (`h:` `<h->` `<i:>`) followed by functionality (`ello` `Hello` `<bs><h->!`)
* Program starts with both modes on. First is the `h:ello` mode (C:\dna\se.txt setting -> `CtrlScanOnlyMode: 0`). In this mode all's you have to do is press `h` (Strand must be cleared first. To clear strand press `pause break` or double press `ctrl`) in a text area for output
* Mode two: `<h->Hello`. In this mode, shortcuts must start with a `<`. To get into mode two you must press ctrl first (`strand: <`)
* To enable just mode two, in se.txt set `CtrlScanOnlyMode` to true (`CtrlScanOnlyMode: 1`)
* Mode one examples: `h:ello` `h-ello`
* Mode two examples: `<h:ello` `<h-ello` `<h:>ello` `<h->ello` `<h>ello` 
* Connectable examples: `<h:>ello` `<h->ello`
* When changing se.txt, press `ctrl` `s` `e` or `<se` for settings to take effect without restarting the program
* There is a mode three which is `StrandLengthMode: 1`. In this mode there is no mode one so the shortcut is the strand length of three `StrandLength: 3`. Example: hello (`hel`lo). Press `h` `e` `l` for output `lo`