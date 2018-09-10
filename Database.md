# dnaspider.exe Database
## C:\dna\db.txt example
`<h->Hello`
<br>`<i:><bs><h->!`
## Explained
Custom Keyboard Shortcut (input) | Functionality (output) | Description
--- | --- | ---
`<h->`<br><sub>Ctrl H</sub> | `Hello` | Basic example: Press ctrl `<`, release, then press `h` to run the proceeding functionality `Hello`. The `-` sign auto backspaces the amount of characters before it and marks the end of custom shortcut.<br><br>Can also look like this: `<h-Hello` `<h><bs>Hello` `<h:<bs>Hello` or `<h:><bs>Hello`
`<i:>`<br><sub>Ctrl I</sub> | `<bs><h->!` | Connected example: Press ctrl `<`, release, then press `i` to run the functionality. Functionality starts with a backspace `<bs>` then `<h->` pretty much searches db.txt for a matching `<h->` in the beginning of a line and if found outputs that lines functionality/output and stops running when reaches `!` at the end of line.<br><br>Connection syntax `<i:>` or `<i->`
## 🐱‍👤 Note
If database db.txt does not auto create it must be created manually. 
<br><br>To create db.txt, right click in c:/ drive, new folder -> named dna, and in the dna folder, right click, new, text document -> named db.txt
<br><br>Each line in db.txt is for its own custom shortcut -> functionality.
<br><br><strong>[More info](https://github.com/dnaspider/dna/wiki/db.txt)</strong>
