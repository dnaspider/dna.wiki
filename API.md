# <span title="">👽</span>[dnaspider.exe](https://github.com/dnaspider/dna/releases "Programmable keyboard software")
<span title="Output&#13;&#13;dnaspider.exe will simulate&#13;&#13;API's are placed in front of the first :, -, >, ->, or :> of each line (db.txt).">&lt;API&gt;</span> | Description | <span title='Database C:\dna\db.txt&#13;&#13;Build and store INPUT->OUTPUT codes for the program in this file &#13;&#13;Each line in db.txt is its own slot for its own INPUT->OUTPUT functionality &#13;&#13;The beginning of a line is where to put the strand which is your custom keyboard shortcut input pattern (test) &#13;&#13;It is then followed by one of these symbols:&nbsp; ->&nbsp; -&nbsp; :&nbsp; >&nbsp; or&nbsp; :>&nbsp; which marks the end of the strand (test-) &#13;&#13;The rest of the line is the custom output functionality that dnaspider.exe will run and execute (API...)'>[db.txt](https://github.com/dnaspider/dna/wiki/Database)</span> | <span title='dnaspider.exe settings C:\dna\se.txt &#13;&#13;Customize the program by adjusting the values in the settings file. Toggle through the many options to find what works best for you&#13;&#13;Press LEFT_CTRL + S inside of Code.exe after editing C:/dna/se.txt to auto push the new settings to dnaspider.exe&#13;&#13;For LEFT_CTRL + S settings hot reload (SeHotReload: 1), the window has to have the following title: "se.txt - Visual Studio Code"&#13;&#13;Can also update settings manually by pressing RIGHT_CTRL S E or by restarting the program after saving the file'>[se.txt](https://github.com/dnaspider/dna/wiki/Settings)</span>
--- | --- | --- | ---
<span title="ABC...&#13;abc...">`A-Z`</span> <span title="0123...&#13;!@#$...">`0-9`</span> <span title="`">`~`</span> <br><span title="{">`[`</span> <span title="}">`]`</span> <span title="\|">`\`</span> <br><span title=":">`;`</span> <span title='"'>`'`</span> <span title="<">`,`</span> <br><span title=">">`.`</span> <span title="?">`/`</span> <span title="_">`-`</span> <br><span title="+">`=`</span> `🕷` `⌨` | <span title="Keyboard functionality">⌨</span> Press key<br>(dnaspider.exe will simulate ⌨) | <br><span title='In this example, "test" is your shortcut/input strand &#13;&#13;Press/type "test" for dnaspider.exe to run the output &#13;&#13;Output starts after the first -> - : > or :> character in its line &#13;&#13;The "-" after the input is an auto BACKSPACE option (test-) which will automatically BACKSPACE the input strand&#13;&#13;Next, the program outputs the rest of the line: "Output Goes Here" &#13;&#13;Press SCROLL_LOCK or EQUAL + ESC to repeat the output. &#13;&#13;SCROLL_LOCK repeat will not remember input when using &nbsp;- &nbsp;or &nbsp;: &#13;&#13;Use &nbsp;> &nbsp;to remember input (test>)'><pre><a href="https://github.com/dnaspider/dna/wiki/Input-map" title='This is your input strand keyboard pattern shortcut&#13;&#13;⌨ To run, type the strand "test" and dnaspider.exe will run the output "Output Goes Here"&#13;&#13;====dnaspider.exe====&#13;strand: t&#13;strand: te&#13;strand: tes&#13;strand: test&#13;&#13;Press SCROLL_LOCK or EQUAL + ESC to repeat output'>test</a><span title='The minus sign marks the end of the input strand (test-) &#13;&#13;The minus is also an auto BACKSPACE option that will automatically BACKSPACE the input strand &#13;&#13;The following ">" is ignored &#13;&#13;Connect input to output options (INPUT->OUTPUT): &#13;&#13;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->  &nbsp;&nbsp;&nbsp;-  &nbsp;&nbsp;&nbsp;>  &nbsp;&nbsp;&nbsp;:  &nbsp;&nbsp;&nbsp;or  &nbsp;&nbsp;&nbsp;:>&#13;&#13;INPUT e.g. &#13;test->  &nbsp;test-  &nbsp;test>  &nbsp;test:  &nbsp;or  &nbsp;test:> &#13;&#13;Note: &#13;-&nbsp; and&nbsp; :&nbsp; will not remember the input for a repeat  &#13;&#13;Use&nbsp; >&nbsp; instead to remember an input (test>API...)&#13;&#13;Press SCROLL_LOCK or EQUAL + ESC for repeat'><strong><a href="#">-></a></strong></span><span title='&lt;API&gt; output &#13;&#13;"Output Goes Here" &#13;&#13;dnaspider.exe will run the output&#13;&#13;Output codes are placed to the right of the first &nbsp;-> &nbsp;- &nbsp;: &nbsp;> &nbsp;or &nbsp;:> &nbsp;of each line in db.txt (strand->OUTPUT)'>&lt;API&gt;Output Goes Here</span><sub><sub>&nbsp;&nbsp;&nbsp;&nbsp;<em><a href="#">...</a></em></sub></sub></pre></span> | <span title="dnaspider.exe ignore A-Z input is False">`Ignore_A-Z: 0`</span><br><span title="False">`Ignore_0-9: 0`</span>
<span title="dnaspider will hold CTRL on the keyboard">`<ctrl>`</span><br><span title="Hold SHIFT">`<shift>`</span><br><span title="Hold ALT">`<alt>`</span><br><span title="Hold WIN">`<win>`</span> | ⌨ Hold key | `test-><alt><f4><alt->`
<span title="dnaspider will release CTRL key">`<ctrl->`</span><br><span title="Release SHIFT">`<shift->`</span><br><span title="Release ALT">`<alt->`</span><br><span title="Release WIN">`<win->`</span> | ⌨ Release key | <span title="Press RIGHT_CTRL T E S T to have dnaspider press CTRL V. &#13;Press SCROLL_LOCK for repeat.">`<test-<ctrl>v<ctrl->`</span>
<span title="dnaspider will press UP">`<up>`</span><br>`<right>`<br>`<down>`<br>`<left>`<br>`<delete>`<br>`<esc>`<br>`<bs>`<br>`<home>`<br>`<end>`<br>`<space>`<br>`<tab>`<br>`<enter>`<br>`<ctrl 1>`<br>`<shift 1>`<br>`<alt 1>`<br>`<win 1>` | ⌨ Press key | `test:<bs4>Test`
`<key+>` | ⌨ Variable press | `<test-><+:1><down+>` | `Assume: 1`
`<key++>` | ⌨ Auto increment 1 | `<test-><down++>`
<span title="Options:&#13;&#13;<up><up>&#13;<up 2>&#13;<up* 2>">`<up*2>`</span> | ⌨ Multi Press | `test><bs4><up*2><down 2>`
`<menu>` | ⌨ Press Menu key
`<pause>` | ⌨ Press PAUSE_BREAK
`<pu>` | ⌨ Press PG UP/Page Up
`<pd>` | ⌨ Press PG DN/Page Down
`<ins>` | ⌨ Press INS/Insert
`<ps>` | ⌨ Press PRT SC/Print Screen
`<f1>` | ⌨ Press F1 (F1-F12)
`<caps>` | ⌨ Press CAPS_LOCK
<span title="🖱️ pointer">`<xy:0 0>`</span> | <span title="🖱️ Functionality">🖱️</span> Move pointer to x y position<br><br>Press P + ESC to get and print `<xy:>` | <span title="Toggle desktop icons">`test:<xy:0 0><rc>v<right><down>d<rp>`</span>
`<x:>` | 🖱️ Move pointer X | `test:<x:7><'Current X coordinate + 7>`
`<y:>` | 🖱️ Move pointer Y | `test:<y:-7><'Current Y coordinate - 7>`
<span title="🖱️ Return pointer">`<rp>`</span> | 🖱️ Return pointer  | `test-><'rp is auto set in beginning><xy:0 0><,1000><rp>`
<span title="🖱️ Return pointer">`<XY>`</span> | 🖱️ Move pointer to `<XY: X Y>` coordinates | `test-><XY: 0 0><yesno: Press yes to move 🖱 pointer to XY coordinates.><XY>` 
<span title="🖱️ Return pointer">`<XY:>`</span> | 🖱️ Set `<XY: X Y>` in background for `<XY>` or `<RGB:>` <br><br>Press CAPS_LOCK then P + ESC to get and print `<XY:>` | `test-><XY: 0 0><RGB: 255 255  255><'found><yesno: Press yes to move 🖱 to rp:0 0><XY>`
`<xy>` | ⌨ Print 🖱️ X Y | `<test-><xy>`
`<~>` | 🖱️ Get cursor X Y position
`<~~>` | 🖱️ Set cursor X Y position
`<lc>` | 🖱️ Left click
`<rc>` | 🖱️ Right click
`<mc>` | 🖱️ Middle click
`<lh>` | 🖱️ Left hold
`<rh>` | 🖱️ Right hold
`<mh>` | 🖱️ Middle hold
`<lr>` | 🖱️ Left release
`<rr>` | 🖱️ Right release
`<mr>` | 🖱️ Middle release
`<sl>` | 🖱️ Scroll left
`<su>` | 🖱️ Scroll up
`<sr>` | 🖱️ Scroll right
`<sd>` | 🖱️ Scroll down
`<sleep:1500>`<br><span title="Milliseconds sleep">`<ms:1500>`</span><br><span title="Shortcut syntax">`<,1500>`</span> | ⌛ Sleep | `test-<sleep:1000>1<ms:1000>2<,1000>3`
<span title="150 millisecond delay">`<,>`</span> | ⌛ Dynamic sleep<br><br>PAUSE/ESCAPE loop option: <span title="⌛ <,*#>&#13;&#13;PAUSE/ESCAPE loop option&#13;&#13;<,*2> = 150ms * 2&#13;&#13;Extrapolates to: <,><,>&#13;&#13;Hold ESCAPE or press PAUSE_BREAK then ESCAPE to stop. &#13;&#13;Toggle PAUSE_BREAK to pause/resume ">`<,*2>`</span> | `<test->1<,>2<,*7>3` | <span title='<,> = 150 millisecond delay'>`CommaSleep: 150`</span>
`<speed:>` | ⌛ Output speed <br><br>Reverts to 0 when finished | `test-<speed:1000>...`
<span title='Signature &#13;<app: TITLE, *1, 333ms, else:> &#13;&#13;Use "<" to reconnect &#13;<app: db.txt - Visual Studio Code, 30, 333, <else:> &#13;&#13;Use "-" ":" or "," to loop until true ("," default: 1x 333ms loop) &#13;<app: db.txt - Visual Studio Code, 1, 1000, :>a&#13;<app: dnaspider,>&#13;&#13;Link variant&#13;Use comma for default 1 *, 1 ms, continue regardless &#13;&#13;<app: dnaspider,1,1,>&#13;<app: dnaspider, 1, 1, <>1'>`<app:>`</span> | Show and set app to foreground via TITLE <br><br>Select an app then select db.txt and press <br>`A + ESC` for `<app:TITLE>` | <span title='Clear strand then press "test1" will auto backspace the input "test1" &#13;then will look for an app with the title "untitled.txt - Visual Studio Code" and if found &#13;will continue running to print "1" otherwise will stop.'>`test1-><app:Untitled.txt - Visual Studio Code>1`</span><br><br><span title='Clear strand then press "test2" will auto backspace the input "test2" &#13;then will look for an app with the title "untitled - Visual Studio Code" up to 10 &#13;times every 555 ms and if found will continue running to print "1" &#13;otherwise will link to "else:" and print "0".'>`test2-><app: untitled.txt - Visual Studio Code, 10, 555, else:>1`</span><br><br><span title='Use "<" to reconnect &#13;&#13;If "<app: ● database_name.txt - Visual Studio Code,1,1000,:>" not found, will link to "<else:>" &#13;to print "0" then will reconnect to print "1".'>`test3-><app: ● database_name.txt - Visual Studio Code, 10, 555, <else:>1`</span><br><br>`<else:>0`<br><br><span title='Self loop&#13;&#13;Use "-" ":" or "empty ," to loop until true'>`test4-><app: ● database_name.txt - Visual Studio Code, 1, 555, :>1`</span><br><br><span title='Self loop&#13;&#13;Use "-" ":" or "empty ," to loop until true'>`test5-><app: ● database_name.txt - Visual Studio Code,>1`</span>
<span title='Signature &#13;<App: TITLE, *1, 333ms, else:> &#13;&#13;Use "<" to reconnect &#13;<App: TITLE, *1, 333ms, <else:> &#13;&#13;Use " " for <true:> or <false:> connect option &#13;Use "&" or "&#124;" for And or OR &#13;<App: TITLE &#124; TITLE, *1, 333ms, true: false:>'>`<App:>`</span> | Continue if app in foreground | `<test-><App: db.txt - Visual Studio Code \| ● db.txt - Visual Studio Code, 1, 1000, true: false:>` <br> `<true:>1` <br>`<false:>0` <br> `<test-><App: db.txt - Visual Studio Code \| ● db.txt - Visual Studio Code, 1, 1000, <true: <false:>2` <br>Use `<` in the last slot to reconnect. `<true: <false:`
`<app>` | ⌨ Print app title<br><br>Select window, then jump back into db.txt and run or press `A + ESC`. | `<test-><app>`
`<'>` | db.txt comments | `test:<'comments>`
`<''>` | db.txt ignore right | `test:<''comment out>ignored`
`<'''>` | db.txt ignore below<br><br>Place `<'''block>` in the beginning of a line
`<yesno:>` | Verify message | `test:<yesno:Continue?>`
`<beep>` | Alert sound
`<a:>` | ⌨ Alt codes, emoji | <br><span title='Press "test" to print the ⏱ emoji&#13;'>`test-<a:23F1>`</span> <sub><sub><sub><hr></sub></sub></sub></sub><sub>Or use</sub><br><span title="se.txt&#13;Unicode: 1">`test-⏱`</span><br>&nbsp; | [⏱](https://github.com/dnaspider/dna/wiki/Alt-code,-emoji "More examples")<sub><sub><sub><sub><hr></sub></sub></sub></sub><sub><br></sub>`Unicode: 1`
<span title="Add">`<+:>`</span> <br><span title="Minus">`<-:>`</span> <br><span title="Times">`<*:>`</span> <br><span title="Divide">`</:>`</span> <br><span title="Remainder">`<%:>`</span> | ⌨ Calc. | <span title='Press "test" to run. <+:1&gt; adds 1 to whatever is in <+&gt; then prints the result. &#13;&#13;Use <*:0&gt; to reset <+&gt;'>`test-<+:1>`</span> | <span title="If Assume: 1, calculate in the background. Use <<:\d&gt; to print &#13;">`Assume: 0`</span>
<span title="Total">`<+>`</span> | ⌨ Total | <span title="Press CtrlKey (SCRLK) T E S T CtrlKey to run&#13;&#13;Will add 1 to (total) <+&gt;; print, times it by 7; print, then prints total again&#13;&#13;se.txt CtrlKey: 145 is the SCROLL_LOCK (145) key">`<test-><+:1> <*:7> <+>`</span> | `Assume: 0` <br><span title="SCRLK">`CtrlKey: 145`</span>
<span title="Stops running if <+&gt; is true">`<if+:>`</span> | If calc total, stop <br><br>Options: <br><span title="Is equal to &#13;&#13;Use :, e, or = &#13;&#13;e.g., <if+:1&gt;">`==`</span> <span title="Not equal to &#13;&#13;Use !=, n, or the word not &#13;&#13;e.g., <if+!=:7&gt;">`!=`</span> <span title="Less than &#13;&#13;Use <, L, or l">`<`</span> <span title="Less than or equal to &#13;&#13;Use <=, l= or le">`<=`</span> <span title="Greater than &#13;&#13;Use g instead of &gt;">`g`</span> <span title="Greater than or equal to &#13;&#13;Use g= or ge">`g=`</span> <br><br><span title="Space&#13;&#13;&lt;t-&lt;if+ge:3 true:>">Use ` `&nbsp; to run `<true->` option<br>e.g., `<if+!=:0 true->`<br><span title="Pointing to ' ' (space)">---------------^</span></span> <br><br><span title="Reconnect&#13;&#13;&lt;t-&lt;if+:10 &lt;true:>4">Use `<` to reconnect<br>e.g., `<if+==:1 <true->x`<br><span title="Pointing to <">----------------^</span></span> <br> | <hr><pre>°<span title="RCTRL T RCTRL">&lt;t-></span><br>	<+:1><br>	<<:\d><br>	<span title="Total >= 10">&lt;if+ge:10></span><br>&lt;t-><br>°<span title="Reset (total) <+&gt;&#13;&#13;RCTRL R E RCTRL&#13;&#13;e.g., Strand: <re">&lt;re-></span>	<*:0><br>°</pre><hr> | <hr><sup><br></sup><pre><span title="Print&#13;Assume: 0">Assume			1</span><br>DbMultiLineDelimiter	°<br>CloseCtrlMode		1</pre><sup><br></sup><hr>
`<se>` | Load settings | <span title="Press RIGHT_CTRL S E to load settings">`<se:<se>`</span> | <span title="Set ShowSettings to 1 to output all the settings to the console.">`ShowSettings: 1`</span>
`<db>` | Print database | <span title="Press RIGHT_CTRL D B to show settings">`<db:<db>`</span>
`<v>` | Toggle visibility | <span title="Press RIGHT_CTRL V to show/hide program">`<v:<v>`</span>
<span title='Signature &#13;&#13;<rgb: red green blue X Y, *, ms, else->&#13;or <rgb: red green blue X Y, *, ms, true- false->&#13;&#13;Use "<" to reconnect &#13;<rgb: 255 255 255, 5, 1000, <else->&#13;&#13;Use "-" or ":" to loop until true &#13;<rgb: 255 255 255, 1, 1000, ->&#13;&#13;<rgb: 255 255 255 0 0, 1, 1000, true- false->&#13;Use " " for <true:> <false:> connect &#13;'>`<rgb:>`</span> | Continue running code if `<rgb:>` data found in `<xy:>` location <br><span title="Signature &#13;&#13;Default:&#13;<rgb: red green blue X Y, 1, 333>">`<rgb:red green blue X Y,*,ms,true- else->`</span>  (X Y optional) <br><br>Press `P + ESC` then `R + ESC` to get and print `<xy:><rgb:>` <br><br><span title="Desktop -> Display settings -> Scale and layout -> Change the size of text apps, and other items -> 100% (RgbScaleLayout: 1.00)&#13;&#13;E.g.&#13;[225%]&#13;RgbScaleLayout: 2.25">DPI: Display settings -> Scale and layout -> 100%</span> | `test1-><xy:0 0><rgb:255 255 255><+:1>`<br><span title="3 tries, 1000ms in between: If <rgb:> data @ <xy:> location then output <+:1> counter otherwise link to <else->."><br>`test2-><xy:0 0><rgb:255 255 255,3,1000,else-><+:1>`</span><br><br><span title='Use "<" to reconnect'>`test3-><xy:0 0><rgb:255 255 255,3,1000,<else->1`</span> <br><br>`<else->0`<br><br><span title='Self loop&#13;&#13;Use "-" or ":" to loop until true'>`test4-><rgb: 255 255 255, 1, 1000, ->1` | <span title="100%">`RgbScaleLayout: 1.00`</span>
<span title="<RGB: red green blue X Y, *, milliseconds, else:>">`<RGB:>`</span> | Continue running code if <span title="<RGB: red green blue X Y>">`<RGB:>`</span> data is found in <span title="🖱️ Return pointer">`<XY:>`</span> location. <br><br>Place cursor in db.txt and press (`CAPS_LOCK`) `P + ESC` then `R + ESC` while over desired pixel to get and print `<XY:><RGB:>` <br><br><span title='Desktop -> Display settings -> Scale and layout -> Change the size of text apps, and other items -> 100% (RgbScaleLayout: 1.00)'>Display settings -> Scale and layout -> 100%</span> | `test1-><XY:0 0><RGB:255 255 255>1` <br><br>`test2-><RGB:255 255 255 0 0>1` | <span title="DPI 100%">`RgbScaleLayout: 1.00`</span>
`<RGB~:>` | If RGB is true, goto its XY | `<test-><RGB~: 0 0 0 0 0 \| 1 1 1 0 0,><rc>`
`<rgb>` | ⌨ Print rgb | `<test-><lt:>rgb:<rgb> <xy>>` <br>`<lt:><shift>,<shift->`
`<RGB\|>`<br>`<RGB&>` | ⌨ RGBXY to cb | `<test-><RGB&3><ctrl>v<ctrl->` (3 seconds)
`<rgbxy>` | ⌨ <span title="Hover over pixel. Run code (will get current X Y), then reposition cursor elsewhere. Wait 3 seconds.">`<RGB: R G B X Y,>` to cb<br>(3 Second delay)</span> | `<test-><rgbxy><ctrl>v<ctrl->`
`<rand:>` | ⌨ Print random number | `test-><rand:>`
`<rand:>` | ⌨ Print random number in range | `test-><rand:0,1>`
`<rand>` | ⌨ Print random lowercase letter | `test-><rand>`
`<Rand>` | ⌨ Print random uppercase letter | `test-><Rand>`
`<Rand:>` | ⌨ Print random lowercase or uppercase letter | `test-><Rand:>`
`<cb:>` | Set clipboard (⌨ Auto CTRL + V if CAPS) | `test-><cb:Test>`
`<replace:>` | Regex replace cb | `test-><app:dnaspider.exe><replace:T,t><app:TITLE><ctrl>v<ctrl->` <br><br><span title="Replace line feed">`<test-><replace:\r\n,>`</span>
<span title="Signature &#13;&#13;<ifcb: clipboard data> or <ifcb: cb, 1, 333>  (default) &#13;<ifcb: cb, *, ms, else->  (If fail, run <else->) &#13;<ifcb: cb, *, ms, <else->  (If fail, run <else->, then reconnect)  &#13;<ifcb: cb, 1, 1000, ->  (Loop until true) ">`<ifcb:>`</span> | Continue running if clipboard is equal to: <br><br>Options: <br><span title=":, e, or =">`==`</span> <span title="not&#13;&#13;n or !">`!=`</span> <span title="L">`<`</span> <span title="l= or le">`<=`</span> <span title=">">`g`</span> <span title=">= or ge">`g=`</span> | `test-><ifcb: test>1`
`<ifcb!:>` | Continue if cb not equal to:
`<ifcbg:>` | Continue if cb greater than:
`<ifcbge:>` | Continue if cb greater than or equal to:
`<ifcbl:>` | Continue if cb less than:
`<ifcble:>` | Continue if cb less than or equal to:
`<ifcbf:>` | Continue if cb find: (regex_search) | `test-><'search once><ifcbf: ^https>1`<br><br>`<test-><'search loop><br><ifcbf: ^https, 1, 1000, test->1`
`<ifcbF:>` | Continue if cb find:
`<ifcbS:>` | Continue if cb starts with:
`<ifcbE:>` | Continue if cb ends with:
`<ifcba:>` | Continue if cb substr: | `<test-><ifcba:0 1 x>1`
`<ifcbA:>` | Continue if cb find + offset: | `<test-><ifcbA:1 x>1`
<span title="Clipboard length">`<cl>`</span> | ⌨ Cb length to cb | `<t-><cl><,><ctrl>v<ctrl->`
`<time>` | ⌨ Output the time
`<time:>` | ⌨ Output timestamp
`<ift:>` | Continue if time <br><br>Options: <br><span title=":, e, or =">`==`</span> <span title="not &#13;&#13;n or !">`!=`</span> <span title="L">`<`</span> <span title="l= or le">`<=`</span> <span title=">">`g`</span> <span title=">= or ge">`g=`</span> | `<test-><ift:22:29:55,>1` <br><br>`<test1-><ift:22:29:55,1,1000,:><'or><ift:22:29:55,>1`
`<ifh:>` | Continue if hour <br><br>Options: <br><span title=":, e, or =">`==`</span> <span title="not &#13;&#13;n or !">`!=`</span> <span title="L">`<`</span> <span title="l= or le">`<=`</span> <span title=">">`g`</span> <span title=">= or ge">`g=`</span> | `<test-><ifh:22>1`
`<ifm:>` | Continue if minute <br><br>Options: <br><span title=":, e, or =">`==`</span> <span title="not &#13;&#13;n or !">`!=`</span> <span title="L">`<`</span> <span title="l= or le">`<=`</span> <span title=">">`g`</span> <span title=">= or ge">`g=`</span> | `<test-><'in one minute (ESC: Stop)...><ifm+:1>1`
`<ifs:>` | Continue if second (+5 option) <br><br>Options: <br><span title=":, e, or =">`==`</span> <span title="not &#13;&#13;n or !">`!=`</span> <span title="L">`<`</span> <span title="l= or le">`<=`</span> <span title=">">`g`</span> <span title=">= or ge">`g=`</span> | `<test-><'+ sec wait option (ESC: Stop)><ifs:+5,>1` <br><br>`<test1-><'hard five sec wait><ifs+:5>1`
`<<:>` | Static output message <br><br>Options: <br>`\n` Newline<br>`\t` TAB <br>`\T` Time<br>`\g` ">" <br>`\a` Beep<br>`\c` Clipboard <br>`\1` 1-9 Color <br>`\'` Blank<br>`\d` Run <span title="&lt;+>">calc.</span><br>`\+` Print <span title="&lt;+>">calc.</span><br>`\m` Print <span title="DbMultiLineDelimiter">&lt;ml></span><br><br> | `<test-><<:\T\n\4<\1test\4\g\8\n?\a\n\'test>`
<span title="<ifcblen=:> or <ifcblene:>">`<ifcblen:>`</span> | Continue if clipboard length: <br><br>Options: <br><span title=":, e, or =">`==`</span> <span title="not&#13;&#13;n or !">`!=`</span> <span title="L">`<`</span> <span title="l= or le">`<=`</span> <span title=">">`g`</span> <span title=">= or ge">`g=`</span> | `<test-><ifcblen:45>1`
<span title="Or <ifcblenn:>">`<ifcblen!:>`</span> | Continue if cb length not equal to:
`<ifcbleng:>` | Continue if cb length greater than:
<span title="<ifcbleng=:>">`<ifcblenge:>`</span> | Continue if cb length greater than or equal to:
<span title="Or <ifcblen<:>">`<ifcblenl:>`</span> | Continue if cb length less than:
<span title="<ifcblenl=:> or <ifcblen<=:>">`<ifcblenle:>`</span> | Continue if cb length less than or equal to:
`<upper>` | uppercase cb contents
`<lower>` | lowercase cb
`<~m>` | se.txt `MultiStrand: 0`
`<~~m>` | se.txt `Multistrand: 1`
`<db:>` | Switch `Database` <br>Uppercase: auto comment | `<test-><DB: C:\dna\database.txt>` | `Database: C:\dna\database.txt`
`<se:>` | Switch `Settings` | `<test-><se: C:\dna\settings.txt>` | `Settings: C:\dna\settings.txt`
`<r:>` | Switch `ReplacerDb` database <br>Default: db.txt | `<test-><R: C:\dna\r.txt><'{test}>{test:}{test-}{test>}` <br> `test: 1` <br>`test-1` <br>`test>1` | `ReplacerDb: C:\dna\r.txt`
`<^>` | Flip, then toggle settings back (for `RSHIFT + RCTRL`) after next run | `<test->1<^>` | `RSHIFT+CtrlKey_ToggleCloseCtrlMode: 1` <br>`RSHIFT+CtrlKey_ToggleCtrlScanOnlyMode: 1` <br>`RSHIFT+CtrlKey_ToggleKeep: 1`
`<^^>` | Flip `CloseCtrlMode` `CtrlScanOnlyMode` <br><sub>(for `RSHIFT + RCTRL`)</sub>
`<ml>` | ⌨ Print `DbMultiLineDelimiter` | <hr><pre><span title="Newline">°</span><span title="RCTRL T E S T RCTRL">&lt;test-></span><span title="Ignore TAB">	</span><span title="⌨ Output DbMultiLineDelimiter (first character)">&lt;ml></span><br><span title="Newline">°</span></pre><hr> | <hr><pre><span title="db.txt multi line delimiter (first character)&#13;&#13;Auto ignore new lines and tabs (\n \t)&#13;&#13;Default: \n">DbMultiLineDelimiter</span>	<span title="Delimiter for newline&#13;&#13;First character only">°</span><br>Unicode			<span title="True">1</span><br>CloseCtrlMode		1</pre><hr>
`<!>` | No clear strand after run | `+++:<<:+++\n>` <br>`++:<!><<:++\n>` <br>`+:<!><<:+\n>`<br><br>(F12, F12, F12) | `StrandLengthMode: 1` 
`<!:>` | Set strand after run | `<t-<!:<test>` | `CloseCtrlMode: 0` <br>`CtrlScanOnlyMode: 0` <br>`Ignore_F1-F12: 0`
`<!!:>` | Multi run in background <br><br><sub>syntax</sub> <br><span title="or &lt;!!: connect- ms&gt;">`<!!: connect: ms>`</span> <br><br>`connect:` will connect to `<2:>`<br><br> `ms` (milliseconds) spacer will be `2222`<br> | `<!!: <2: 2222>` | `CloseCtrlSpacer: 120` <br><sub>(Default `ms`)</sub>
`<!!!:>` | Set repeat; end | `<t->1<!!:<2:><!!:<2:>3<!!!:<t->` <br>`<2:><,1000>2` 
`<dna>` | ⌨ Run @ startup | `<dna><<:\nWelcome to dnaSpider\nH+ESC\t\tToggle Visibility\nX+ESC\t\tExit>`
`{}` | ⌨ Replacer | `<test->{test:}`<br>`test:1` | `Replacer: 1`<br>`ReplacerDb: c:\dna\db.txt`
`{'}` | `{'ignore}` | `<test->0{'comment}1` | `Replacer: 1`
`<dna:>` | Change program title | `<test-><dna: Program>`
<span title="Signature&#13;<ifxy:X Y,*,ms,T: F:>">`<ifxy:>`</span> | 🖱️ Continue if xy<br><sub>Use <span title="<ifxy:0 .>">`.`</span> instead of actual x or y for current position<br>Use <span title="<ifxy: 0 0,3,1000,< f:>1">`<`</span> in the true or false slot for continue</sub> | <span title="Pacman mouse">`<t-><ifxy:0 .,1,150,<l: <><ifxy:. 0,1,150,<u: <><ifxy:1638 .,1,150,<r: <><ifxy:. 864,1,150,<d: <><,150><t->`<br>`<l:><xy:1637 .>`<br>`<u:><xy:. 863>`<br>`<r:><xy:1 .>`<br>`<d:><xy:. 1>`</span> | <sub><span title="Desktop">🖥️ Display settings<br>Scale [250%]<br>Resolution [4096 x 2160]</span></sub>
`<~~esc>` | Enable `ESC` and `PAUSE_BREAK` | | `NoEscapeOrPause: 0`
`<~esc>` | Disable `ESC` and `PAUSE_BREAK` | | `NoEscapeOrPause: 1`
`<#:>` | ASCII Calculator (to cb) | `<test-><#: x>`
`<repeat>` | ⌨ Repeat previous | `<test-><repeat>` | `ManualRepeat: 1`
`<audio:>` | 🔊 Play audio | `<test-><audio: play c:\dna\1.mp3>`
`<Audio:>` | 🔊 Play .wav | `<test-><Audio: c:\dna\1.wav>`


`<a:>`
`<alt>`
`<alt->`
`<app>`
`<app:>`
`<App:>`
`<audio:>`
`<Audio:>`
`<bs>`
`<caps>`
`<cb:>`
`<ctrl>`
`<ctrl->`
`<db>`
`<db:>`
`<delete>`
`<dna>`
`<dna:>`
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
`<if+:>`
`<ifcb:>`
`<ifcblen:>`
`<ifhour:>`
`<ifminute:>`
`<ifsecond:>`
`<iftime:>`
`<ifxy:>`
`<ins>`
`<lc>`
`<lh>`
`<lr>`
`<left>`
`<menu>`
`<ml>`
`<mc>`
`<mh>`
`<mr>`
`<ms:>`
`<pause>`
`<pd>`
`<ps>`
`<pu>`
`<r:>`
`<rand:>`
`<rand>`
`<Rand>`
`<Rand:>`
`<replace:>`
`<rc>`
`<rh>`
`<rr>`
`<rp>`
`<right>`
`<repeat>`
`<rgb:>`
`<rgb>`
`<RGB:>`
`<RGB~:>`
`<RGB|>`
`<RGB&>`
`<rgbxy>`
`<se>`
`<se:>`
`<shift>`
`<shift->`
`<sleep:>`
`<sl>`
`<su>`
`<sr>`
`<sd>`
`<space>`
`<speed:>`
`<tab>`
`<time>`
`<time:>`
`<up>`
`<v>`
`<win>`
`<win->`
`<xy>`
`<xy:>`
`<XY:>`
`<x:>`
`<y:>`
`<yesno:>`
`<~>`
`<~~>`
`<~esc>`
`<~~esc>`
`<~m>`
`<~~m>`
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
`<<:>`
`<^>`
`<^^>`
`<!>`
`<!:>`
`<!!:>`
`<!!!:>`
`<#:>`
`{}`
`{'}`
<span title="Get the latest dnaspider.exe release">👽</span>[dnaspider.exe](https://github.com/dnaspider/dna/releases "Programmable keyboard software")