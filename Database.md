On first launch when you press 1 to auto create database, dnaspider.exe creates a .txt file in c:/dna/ with the name db.txt containing these three lines code.
<br><sub><sub><span title="Database: c:\dna\db.txt">==db.txt=========</span></sub></sub>
<br>`h:ello`
<br>`<h->Hello`
<br>`<i:><bs><h->!`
<br><sup><sup>===============</sup></sup>
## Explained
<a href="https://github.com/dnaspider/dna/wiki/Input-map" title="Input strand">Keyboard input pattern</a> | Glue |  Functionality (<a href="https://github.com/dnaspider/dna/wiki/API">output</a>) | Description
--- | --- | --- | ---
`h` | `:` | `ello` | Auto type the text `hello` example. <br><br>To run, make sure the strand is clear then press `h` in a text area. <br><br>Strand can be cleared by toggling backspace, ctrl, or shift + pause break.
<span title="Press Ctrl, release Ctrl, H to run&#13;&#13;=dnaspider.exe=====&#013;strand: <&#13;strand: <h&#13;strand: *found*&#013;==============="><br>`<h`</span><br><sub>Ctrl, H</sub> | `->` | <span title="dnaspider.exe automatically type the text `Hello` for you">`Hello`</span> | Another hello example. <br><br>To run, somewhere in a text area, press <span title="Right ctrl key">`ctrl`</span> or `esc + comma` which produces `strand: <` in dnaspider.exe. Now, press `h`. From there, dnaspider.exe iterates through db.txt looking for the pattern `<h` in the beginning of each line. When found, runs the proceeding functionality to the right of the minus sign which in this line is the text: `Hello`. <br><br>The <span title="Use minus sign for auto backspace">`-`</span> is used to auto backspace the amount of characters before it. <br><br>This example can also look like this: `<h-Hello` `<h><bs>Hello` `<h:<bs>Hello` or `<h:><bs>Hello`
<span title="Press Ctrl, release Ctrl, I to run&#13;&#13;=dnaspider.exe=====&#013;strand: <&#13;strand: <i&#13;strand: *found*&#013;==============="><br>`<i`</span><br><sub>Ctrl, I</sub> | `:>` | <span title="dnaspider.exe automatically presses `Backspace`, connects to <h-> and types `Hello`, disconnects from <h-> and moves on to auto type `!`">`<bs><h->!`</span> | Connect example. <br><br>Press `ctrl` or `esc + comma`, release, then press `i` to run the functionality. Functionality starts with a backspace `<bs>` then proceeds to the `<h->` which will pretty much do a search through db.txt for a matching `<h->` in the beginning of one of the lines. If found, outputs that lines functionality/output. Once finished, continues to the `!` then stops outputting.<br><br>Connect syntax must end with `:>` or `->`. Example: `<i:>` or `<i->`
## 🐱‍👤 Note
If database db.txt does not auto create it must be created manually otherwise delete the c:/dna folder and restart the program.
<br><br>To manually create db.txt, right click in c:/ drive, new folder -> named dna, and in the dna folder, right click, new, text document -> named db.txt. If for some reason you don't see the .txt extension then try this: Press win + e, open the ribbon (ctrl + f1), and in the view tab, select the checkbox ✔file name extensions. Might have to maximize window first.
<br><br>Each line in db.txt is for its own custom shortcut with custom functionality attached.
<br><br><strong>[More info](https://github.com/dnaspider/dna/wiki/db.txt)</strong>
&nbsp;<h1><a href="https://github.com/dnaspider/dna/releases" title="Get the latest dnaspider.exe release">👽</a>[dnaspider.exe](https://github.com/dnaspider/dna/releases "Programmable keyboard software")</h1>
<!--
MADE IN USA
<br>-->