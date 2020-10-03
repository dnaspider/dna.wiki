Signature:<br>
<span title="If RGB">`<rgb: Red, Green, Blue, *, Milliseconds, loop|else|continue>`</span><br>
<br>
<br>
Database (db.txt):<br>
<span title="Run: &#13;RCTRL T E S T RCTRL &#13;&#13;Desc. &#13;If 🖱 cursor X Y pixel is 225,225,225, continue.&#13;&#13;Input:&#13;&lt;test-&gt;&#13;&#13;Output:&#13;&lt;rgb,255,255,255&gt;1">`<test-><rgb:255,255,255>1`</span> <br>
<br>
<br>
Desc.<br>
If true, continue running output.<br>
<br>
<br>
Settings:<br>
`RgbScaleLayout` from se.txt and Display settings->**Scale and layout** from Desktop must match.<br>
(If **300%**, set `RgbScaleLayout: 3.00`)<br>
<br>
<br>
Get RGB:<br>
While 🖱 cursor focus is in db.txt, hover over whichever pixel and press R+ESC to get/print RGB data to db.txt. <br>
<br>
<br>
Run once. <br>
`<rgb:255,255,255>` <br>
<br>
<br>
Run twice (default 333ms in between).<br>
`<rgb:255,255,255,2>` <br>
<br>
<br>
Run twice with 1000 milliseconds in between.<br>
`<rgb:255,255,255,2,1000>` <br>
<br>
<br>
Continue regardless.<br>
`<rgb:255,255,255,1,333,>` <br>
<br>
<br>
Loop until true options: `:` `-` or `,`<br>
`<rgb:255,255,255,1,333,:>` <br>
`<rgb:255,255,255,1,333,->` <br>
`<rgb:255,255,255,>` <br>
<br>
<br>
Connect to `<else->` if false (without reconnect).<br>
`<rgb:255,255,255,1,333,else:>` <br>
`<rgb:255,255,255,1,333,else->` <br>
Eg.<br>
`<test-><rgb:255,255,255,1,333,else->1` <br>
`<else->0` <br>
<br>
<br>
Connect to `<else->` if false; with reconnect option. Use `<` to reconnect.<br>
`<rgb:255,255,255,1,333,<else:>` <br>
`<rgb:255,255,255,1,333,<else->` <br>
Eg.<br>
`<test-><rgb:255,255,255,1,333,<else->1` <br>
`<else->0` <br>
<br>
Same signatures for `<RGB:>`  `<app:>` `<App:>` `<ifcb:>` `<ifcb!:>` `<ifcbg:>` `<ifcbge:>` `<ifcbl:>` `<ifcble:>`.<br>
`<app: Title, *, Milliseconds, loop|else|continue>`<br>
`<ifcb: Clipboard, *, Milliseconds, loop|else|continue>`<br>