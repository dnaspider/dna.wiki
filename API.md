# dnaspider.exe
API | Description
--- | ---
`A-Z` `0-9` `~` `[` `]` `\` <br>`;` `'` `,` `.` `/` `-` `=` | ⌨ Press key
`<ctrl><shift><alt><win>` | ⌨ Hold key
`<ctrl-><shift-><alt-><win->` | ⌨ Release key<br><sub>`<ctrl>v<ctrl->`</sub>
`<up><right><down><left><delete><esc>` <br>`<bs><home><end><space><tab><enter>` | ⌨ Press key
<span title="<up><up>">`<up*2>`</span> | ⌨ Multi Press<br><sub>`<key*#>`</sub>
`<menu>` | ⌨ Press Menu key
`<pu>` | ⌨ Press PG UP/Page Up
`<pd>` | ⌨ Press PG DN/Page Down
`<ins>` | ⌨ Press INS/Insert
`<ps>` | ⌨ Press PRT SC/Print Screen
`<f1>` | ⌨ Press F1 (F1-F12)
<span title="🖱️ pointer">`<xy:0,0>`</span> | 🖱️ Move pointer to x y position<br><sub>`<xy:559,650>`<br>Press Esc + P or Ctrl X Y to get and print `<xy:>`</sub>
`<x:>` | 🖱️ Move pointer x<br><sub>`<x:7>`<br>Current x coordinate + 7</sub>
`<y:>` | 🖱️ Move pointer y<br><sub>`<y:-7>`<br>Current y coordinate - 7</sub>
<span title="🖱️ Return pointer">`<rp>`</span> | 🖱️ Return pointer <br><sub><sub>db.txt</sub></sub> <br>`test-><'rp is auto set in beginning><xy:0,0><,1000><rp>`
<span title="🖱️ Return pointer">`<XY>`</span> | 🖱️ Move pointer to `<XY: x, y>` coordinates <br><sub><sub>db.txt</sub></sub> <br>`test-><XY: 0, 0><yesno: Press yes to move 🖱 pointer to rp coordinates.><XY>`
<span title="🖱️ Return pointer">`<XY:>`</span> | 🖱️ Set `<XY: x, y>` in background for `<XY>` or `<RGB:>` <br>Press Caps lock then Esc + P to get and print `<XY:>` <br><sub><sub>db.txt</sub></sub> <br>`test-><XY: 0, 0><RGB: 255, 255, 255><'found><yesno: Press yes to move 🖱 to rp:0,0><XY>`
`<lc>` | 🖱️ Left click
`<rc>` | 🖱️ Right click
`<mc>` | 🖱️ Middle click
`<lh>` | 🖱️ Left hold
`<rh>` | 🖱️ Right hold
`<mh>` | 🖱️ Middle hold
`<lr>` | 🖱️ Left release
`<rr>` | 🖱️ Right release
`<mr>` | 🖱️ Middle release
`<ls>` | 🖱️ Left scroll
`<rs>` | 🖱️ Right scroll
`<sleep:1500>`<br><span title="Milliseconds sleep">`<ms:1500>`</span><br><span title="Shortcut syntax">`<,1500>`</span> | ⌛ Sleep<br><sub>`<sleep:1500>`<br>Sleep for 1500ms</sub>
<span title="150ms sleep">`<,>`</span> | ⌛ Dynamic sleep<br><sub><sub>se.txt</sub></sub><br><span title="150ms">`CommaSleep: 150`</span><br><sub><sub>db.txt</sub></sub><br><span title="Press Ctrl T E S T to run 1<,>2<,*7>3&#13;Extrapolates to: <test->1<,>2<,><,><,><,><,><,><,>3&#13;&#13;&#183; Escapable&#13;&#183; Press Escape or Pause/Break key to stop">`<test->1<,>2<,*7>3`</span>
`<speed:>` | Output speed<br><sub>`<speed:150>`<br>Reverts to 0 when finished</sub>
`<app:>` | Show and set app to foreground via title<br><span title="e.g.,&#013;<app:New Tab - Google Chrome>&#013;<app:translate - google search - google chrome>"><sub>`<app:Untitled - Notepad>`</sub><span>
`<App:>` | Continue if app in foreground
`<'>` | Comments<br><sub>`<'comments>`</sub>
`<''>` | Ignore right<br><sub>`<''comment out>ignored`</sub>
`<'''>` | Ignore rest of lines in db.txt<br><sub>Place `<'''block>` in the beginning of a line in db.txt to not scan proceeding lines.</sub>
`<yesno:>` | Verify message<br><sub>`<yesno:Continue?>`</sub>
`<beep>` | Alert sound
`<a:>` | ⌨ Alt codes, emoji<br><sub>`<a:23F1>`</sub>[⏱](https://github.com/dnaspider/dna/wiki/Alt-code,-emoji "More examples")
`<+:><-:><*:></:><%:>` | ⌨ Calc. <br>Counter `<+:1>` <br><sub>`<+:150>` `<+:+150>` `<+:-150>`<br>Print answer</sub>
`<+>` | ⌨ Calc. clone<br><sub>`<+:1><*:7><+>`<br>Print `<+>` + 1, `<+>` * 7, then `<+>`</sub>
`<se>` | Print, load settings<br><sub><sub>se.txt</sub></sub><br><span title="False">`StockInterfaceControls: 0`</span><br><span title="True">`ShowSettings: 1`</span><br><sub><sub>db.txt</sub></sub><br><span title="Press Ctrl S E to load settings">`<se:<se>`</span>
`<db>` | Print database<br><sub><sub>se.txt</sub></sub><br><span title="False">`StockInterfaceControls: 0`</span><br><sub><sub>db.txt</sub></sub><br><span title="Press Ctrl D B to show settings">`<db:<db>`</span>
`<v>` | Toggle visibility<br><sub><sub>se.txt</sub></sub><br><span title="False">`StockInterfaceControls: 0`</span><br><sub><sub>db.txt</sub></sub><br><span title="Press Ctrl V to show/hide program">`<v:<v>`</span>
<span title="<rgb: red, green, blue>">`<rgb:>`</span> | Continue running code if `<rgb:>` data found in `<xy:>` location <br><span title="Rgb signature&#13;&#13;Default:&#13;*=1&#13;ms=333">`<rgb:red,green,blue,*,ms>`</span> <br>Press Esc + P then Esc + R to get and print `<xy:><rgb:>`<br><sub><sub>db.txt</sub></sub><br>`test1-><xy:0,0><rgb:255,255,255><+:1>`<br><span title="3 tries, 1000ms in between: If <rgb:> data @ <xy:> location then output <+:1> counter">`test2-><xy:0,0><rgb:255,255,255,3,1000><+:1>`<br><span title="Right click desktop > Display settings > Scale and layout > Change the size of text apps, and other items > 100%">Display settings > Scale and layout must be set to 100%</span>
<span title="<RGB: red, green, blue>">`<RGB:>`</span> | Continue running code if <span title="<RGB: red, green, blue>">`<RGB:>`</span> data is found in <span title="🖱️ Return pointer">`<XY:>`</span> location. <br>Place cursor in db.txt and press (Caps lock) Esc + P then Esc + R while over desired pixel to get and print `<XY:><RGB:>` <br><sub><sub>db.txt</sub></sub><br>`test1-><XY:0,0><RGB:255,255,255>1` <br><span title="Right click desktop > Display settings > Scale and layout > Change the size of text apps, and other items > 100%">Display settings > Scale and layout must be set to 100%</span>
`<rand:>` | ⌨ Print random number<br><sub><sub>db.txt</sub></sub><br>`test-><rand:>`
`<rand:>` | ⌨ Print random number in range<br><sub><sub>db.txt</sub></sub><br>`test-><rand:0,1>`
`<rand>` | ⌨ Print random lowercase letter<br><sub><sub>db.txt</sub></sub><br>`test-><rand>`
`<Rand>` | ⌨ Print random uppercase letter<br><sub><sub>db.txt</sub></sub><br>`test-><Rand>`
`<Rand:>` | ⌨ Print random lowercase or uppercase letter<br><sub><sub>db.txt</sub></sub><br>`test-><Rand:>`

