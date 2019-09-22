# dnaspider.exe
API | Description
--- | ---
`A-Z` `0-9` `~` `[` `]` `\` <br>`;` `'` `,` `.` `/` `-` `=` | Press key
`<ctrl><shift><alt><win>` | Hold key
`<ctrl-><shift-><alt-><win->` | Release key<br><sub>`<ctrl>v<ctrl->`</sub>
`<up><right><down><left><delete><esc>` <br>`<bs><home><end><space><tab><enter>` | Press key
<span title="<up><up>">`<up*2>`</span> | Multi Press<br><sub>`<key*#>`</sub>
`<menu>` | Press Menu key
`<pu>` | Press PG UP/Page Up
`<pd>` | Press PG DN/Page Down
`<ins>` | Press Ins/Insert
`<ps>` | Press PRT SC/Print Screen
`<f1>` | Press F1 (F1-F12)
`<xy:0,0>` | Move pointer<br><sub>`<xy:559,650>`<br>Press Ctrl X Y or Esc + P to get pointer coordinates</sub>
`<x:>` | Move pointer x<br><sub>`<x:7>`<br>Current x coordinate + 7</sub>
`<y:>` | Move pointer y<br><sub>`<y:-7>`<br>Current y coordinate - 7</sub>
`<rp>` | Return pointer
`<lc>` | Left click
`<rc>` | Right click
`<lh>` | Left hold
`<rh>` | Right hold
`<lr>` | Left release
`<rr>` | Right release
`<sleep:1500>`<br><span title="Milliseconds sleep">`<ms:1500>`</span><br><span title="Shortcut syntax">`<,1500>`</span> | Sleep<br><sub>`<sleep:1500>`<br>Sleep for 1500ms</sub>
`<,>` | Dynamic sleep<br><sub><span title="se.txt">`CommaSleep: 150`</span></sub>
`<,*>` | Escapable sleep<br><sub><span title="<,><,><,><,><,><,><,>">`<,*7>`</span><br>Press Esc or Pause/Break key to stop<br><span title="se.txt">`CommaSleep: 150`</span></sub>
`<speed:>` | Output speed<br><sub>`<speed:150>`<br>Reverts to 0 when finished</sub>
`<app:>` | Show and set app to foreground via title<br><sub>`<app:Untitled - Notepad>`<br>`<app:New Tab - Google Chrome>`<br>`<app:translate - google search - google chrome>`</sub>
`<App:>` | Continue if app in foreground
`<'>` | Comments<br><sub>`<'comments>`</sub>
`<''>` | Ignore right<br><sub>`<''comment out>ignored`</sub>
`<yesno:>` | Verify message<br><sub>`<yesno:Continue?>`</sub>
`<beep>` | Alert sound
`<a:>` | Alt codes, emoji<br><sub>`<a:23F1>`</sub>[⏱](https://github.com/dnaspider/dna/wiki/Alt-code,-emoji "More examples")
`<+:><-:><*:></:><%:>` | Calc. <br><sub>`<+:150>` `<+:+150>` `<+:-150>`<br>Print answer</sub>
`<+>` | Calc. clone<br><sub>`<+:1><*:7><+>`<br>Print `<+>` + 1, `<+>` * 7, then `<+>`</sub>
`<se>` | Print, load settings<br><sub><sub>se.txt</sub></sub><br><span title="False">`StockInterfaceControls: 0`</span><br><sub><sub>db.txt</sub></sub><br><span title="Press Ctrl S E to load settings">`<se:<se>`</span>
`<db>` | Print database
`<v>` | Toggle visibility