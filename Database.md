# dnaspider.exe Database
## C:\dna\db.txt example
&lt;h-Hello
<br>&lt;i:&lt;bs&gt;&lt;h-&gt;!
## Note
Database db.txt does not auto create and must be created manually. 
<br>To create db.txt, right click in c:/ drive, new folder named dna, and in the dna folder, right click, new, text document named db.txt.
<br>Each line in db.txt is for its own custom shortcut.
## Explained
Custom Shortcut (input) | Functionality (output) | Description
--- | --- | ---
&lt;h- | Hello | Press ctrl (`<`), release, then press `H` to run the proceeding functionality `Hello`. The `-` sign means auto backspace the amount of characters before the minus sign and marks the end of the custom shortcut. Can also look like this: `<h->Hello` or `<h><bs>Hello`.
&lt;i: | &lt;bs&gt;&lt;h-&gt;! | Press ctrl, release, then press `I` to run the functionality. Functionality pretty much searches db.txt for a matching `<h-` in the beginning of a line and if found outputs that lines functionality/output then continues running (!) till reaches end.