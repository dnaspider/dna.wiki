# <span title="Get the latest dnaspider.exe release">👽</span>[dnaspider.exe](https://github.com/dnaspider/dna/releases "Programmable keyboard software")
<span title="Output">API</span> | Description | <span title="Database c:/dna/db.txt">[db.txt](https://github.com/dnaspider/dna/wiki/Database)</span> | <span title="Settings c:/dna/se.txt&#13;&#13;Press CTRL + S inside of Notepad or VSCode after changing a &#13;setting to auto update the settings or update manually by &#13;pressing RIGHT_CTRL S E or restart the program">[se.txt](https://github.com/dnaspider/dna/wiki/Settings)</span>
--- | --- | --- | ---
`A-Z` `0-9` `~` `[` `]` `\` <br>`;` `'` `,` `.` `/` `-` `=` | <span title="Keyboard functionality">⌨</span> Press key | <sup>Input -> Output/API</sup><br><span title="Press T E S T to print abc123&#13;&#13;Use the minus sign for an auto BACKSPACE option&#13;&#13;SCROLL_LOCK (repeat key) will not remember input&#13;&#13;Output starts after first > so > will be ignored">`test-> abc123`</span><br><span title="Auto BACKSPACE option&#13;&#13;SCROLL LOCK repeat will not remember input">`test- abc123`</span><br><span title="SCROLL LOCK repeat will remember input">`test> abc123`</span><br><span title="Press RIGHT_CTRL T E S T to run&#13;&#13;SCROLL LOCK repeat will remember input">`<test> abc123`</span><br><span title="SCROLL LOCK repeat will not remember input">`test: abc123`</span><br><span title="SCROLL LOCK repeat will remember input&#13;&#13;First > will be ignored">`test:> abc123`</span><br><span title="se.txt&#13;StrandLengthMode: 1&#13;&#13;SCROLL LOCK will not remember input">`test abc123`</span> | `Ignore_A-Z: 0`<br>`Ignore_0-9: 0`
`<ctrl><shift><alt><win>` | ⌨ Hold key | `test-><alt><f4><alt->`
`<ctrl-><shift-><alt-><win->` | ⌨ Release key | `test-<ctrl>v<ctrl->`
`<up><right><down><left><delete><esc>` <br>`<bs><home><end><space><tab><enter>` | ⌨ Press key | `test:<bs4>Test`
<span title="<up><up>">`<up*2>`</span> | ⌨ Multi Press | `test><bs4><up*2><down 2>`
`<menu>` | ⌨ Press Menu key
`<pu>` | ⌨ Press PG UP/Page Up
`<pd>` | ⌨ Press PG DN/Page Down
`<ins>` | ⌨ Press INS/Insert
`<ps>` | ⌨ Press PRT SC/Print Screen
`<f1>` | ⌨ Press F1 (F1-F12)
<span title="🖱️ pointer">`<xy:0,0>`</span> | <span title="🖱️ Functionality">🖱️</span> Move pointer to x y position<br><sub>`<xy:559,650>`<br>Press Esc + P or Ctrl X Y to get and print `<xy:>`</sub> | <span title="Toggle desktop icons">`test:<xy:0,0><rc>v<right><down>d<rp>`</span>
`<x:>` | 🖱️ Move pointer x<br><sub>`<x:7>`<br>Current x coordinate + 7</sub>
`<y:>` | 🖱️ Move pointer y<br><sub>`<y:-7>`<br>Current y coordinate - 7</sub>
<span title="🖱️ Return pointer">`<rp>`</span> | 🖱️ Return pointer  | `test-><'rp is auto set in beginning><xy:0,0><,1000><rp>`
<span title="🖱️ Return pointer">`<XY>`</span> | 🖱️ Move pointer to `<XY: x, y>` coordinates | `test-><XY: 0, 0><yesno: Press yes to move 🖱 pointer to rp coordinates.><XY>`
<span title="🖱️ Return pointer">`<XY:>`</span> | 🖱️ Set `<XY: x, y>` in background for `<XY>` or `<RGB:>` <br>Press Caps lock then Esc + P to get and print `<XY:>` | `test-><XY: 0, 0><RGB: 255, 255, 255><'found><yesno: Press yes to move 🖱 to rp:0,0><XY>`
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
`<sleep:1500>`<br><span title="Milliseconds sleep">`<ms:1500>`</span><br><span title="Shortcut syntax">`<,1500>`</span> | ⌛ Sleep<br><sub>`<sleep:1500>`<br>Sleep for 1500ms</sub> | `test:<sleep:1000>`
<span title="150ms sleep">`<,>`</span> | ⌛ Dynamic sleep | <span title="Press Ctrl T E S T to run 1<,>2<,*7>3&#13;Extrapolates to: <test->1<,>2<,><,><,><,><,><,><,>3&#13;&#13;&#183; Escapable&#13;&#183; Press Escape or Pause/Break key to stop">`<test->1<,>2<,*7>3`</span> | <span title="150ms">`CommaSleep: 150`</span>
`<speed:>` | ⌛ Output speed<br><sub>`<speed:150>`<br>Reverts to 0 when finished</sub> | `test-<speed:1000>...`
`<app:>` | Show and set app to foreground via title | `<np-><app:Untitled - Notepad>`
`<App:>` | Continue if app in foreground
`<'>` | Comments | `test:<'comments>`
`<''>` | Ignore right | `test:<''comment out>ignored`
`<'''>` | Ignore rest of lines in db.txt<br><sub>Place `<'''block>` in the beginning of a line in db.txt to not scan proceeding lines.</sub>
`<yesno:>` | Verify message | `test:<yesno:Continue?>`
`<beep>` | Alert sound
`<a:>` | ⌨ Alt codes, emoji | `test-<a:23F1>`<br> [⏱](https://github.com/dnaspider/dna/wiki/Alt-code,-emoji "More examples")
`<+:><-:><*:></:><%:>` | ⌨ Calc. | `test-<+:1>`
`<+>` | ⌨ Calc. clone | `test:<+:1><*:7><+>`
`<se>` | Print, load settings | <span title="Press Ctrl S E to load settings">`<se:<se>`</span> | <span title="False">`StockInterfaceControls: 0`</span><br><span title="True">`ShowSettings: 1`</span>
`<db>` | Print database | <span title="Press Ctrl D B to show settings">`<db:<db>`</span> | <span title="False">`StockInterfaceControls: 0`</span>
`<v>` | Toggle visibility | <span title="Press Ctrl V to show/hide program">`<v:<v>`</span> | <span title="False">`StockInterfaceControls: 0`</span>
<span title="<rgb: red, green, blue>">`<rgb:>`</span> | Continue running code if `<rgb:>` data found in `<xy:>` location <br><span title="Rgb signature&#13;&#13;Default:&#13;*=1&#13;ms=333">`<rgb:red,green,blue,*,ms>`</span> <br><br>Press Esc + P then Esc + R to get and print `<xy:><rgb:>` <br><br><span title="Right click desktop > Display settings > Scale and layout > Change the size of text apps, and other items > 100%">Display settings > Scale and layout must be set to 100%</span> | `test1-><xy:0,0><rgb:255,255,255><+:1>`<br><span title="3 tries, 1000ms in between: If <rgb:> data @ <xy:> location then output <+:1> counter"><br>`test2-><xy:0,0><rgb:255,255,255,3,1000><+:1>`
<span title="<RGB: red, green, blue>">`<RGB:>`</span> | Continue running code if <span title="<RGB: red, green, blue>">`<RGB:>`</span> data is found in <span title="🖱️ Return pointer">`<XY:>`</span> location. <br><br>Place cursor in db.txt and press (Caps lock) Esc + P then Esc + R while over desired pixel to get and print `<XY:><RGB:>` <br><br><span title="Right click desktop > Display settings > Scale and layout > Change the size of text apps, and other items > 100%">Display settings > Scale and layout must be set to 100%</span> | `test1-><XY:0,0><RGB:255,255,255>1`
`<rand:>` | ⌨ Print random number | `test-><rand:>`
`<rand:>` | ⌨ Print random number in range | `test-><rand:0,1>`
`<rand>` | ⌨ Print random lowercase letter | `test-><rand>`
`<Rand>` | ⌨ Print random uppercase letter | `test-><Rand>`
`<Rand:>` | ⌨ Print random lowercase or uppercase letter | `test-><Rand:>`

`<a:>`
`<alt>`
`<alt->`
`<app:>`
`<App:>`
`<bs>`
`<ctrl>`
`<ctrl->`
`<db>`
`<delete>`
`<down>`
`<enter>`
`<end>`
`<esc>`
`<f1>`
`<f2>`
`<f3>`
`<f4>`
`<f5>`
`<f6>`
`<f7>`
`<f8>`
`<f9>`
`<f10>`
`<f11>`
`<f12>`
`<home>`
`<ins>`
`<lc>`
`<lh>`
`<lr>`
`<ls>`
`<left>`
`<menu>`
`<mc>`
`<mh>`
`<mr>`
`<ms:>`
`<pd>`
`<ps>`
`<pu>`
`<rand:>`
`<rand>`
`<Rand>`
`<Rand:>`
`<rc>`
`<rh>`
`<rr>`
`<rs>`
`<rp>`
`<right>`
`<rgb:>`
`<RGB:>`
`<se>`
`<shift>`
`<shift->`
`<sleep:>`
`<space>`
`<speed:>`
`<tab>`
`<up>`
`<v>`
`<win>`
`<win->`
`<xy:>`
`<XY:>`
`<x:>`
`<y:>`
`<yesno:>`
`<+>`
`<+:>`
`<-:>`
`<*:>`
`</:>`
`<%:>`
`<,*>`
`<'>`
`<''>`
`<'''>`
<span title="Get the latest dnaspider.exe release">👽</span>[dnaspider.exe](https://github.com/dnaspider/dna/releases "Programmable keyboard software")