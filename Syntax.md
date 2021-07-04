Signature:<br>
<span title="If RGB in current 🖱 XY location, continue running">`<rgb: Red Green Blue>`</span><br>
`<rgb: R G B X Y>`<br>
<span title="Default: 1*, 333ms. Check once">`<rgb: R G B X Y, *, ms>`</span><br>
`<rgb: R G B X Y, *, ms, else:>`<br>
<br>
<br>
Use <span title="Space">` `</span>&nbsp;to expand <span title="true: false:">`else:`</span> option:<br>
`<rgb: R G B X Y, *, ms, true: false:>`<br>
<br>
<br>
Use `<` for reconnect:<br>
`<rgb: R G B X Y, *, ms, <true: <false:>1`<br>
<br>
<br>
Use `|` for or:<br>
<span title="If RGBXY or RGBXY">`<rgb: R G B X Y | R G B X Y, *, ms, true: false:>`</span><br>
<br>
<br>
Use `&` for and:<br>
<span title="If RGBXY and RGBXY">`<rgb: R G B X Y & R G B X Y, *, ms, true: false:>`</span><br>
<br>
<br>
Use `:` `-` or `,` to loop<br>
`<rgb: R G B X Y, *, ms, :>`<br>
`<rgb: R G B X Y, *, ms, ->`<br>
<span title="Default: 333ms">`<rgb: R G B X Y,>`</span><br>
<br>
<br>
Few examples (db.txt):<br>
<span title="Run: &#13;RCTRL T E S T RCTRL &#13;&#13;Desc. &#13;If 🖱 cursor X Y pixel is R G B X Y, continue.&#13;&#13;Input:&#13;&lt;test-&gt;&#13;&#13;Output:&#13;&lt;rgb: 255 255 255&gt;1">`<test-><rgb:255 255 255>1`</span> <br>
`<test1-><rgb:255 255 255, 1, 1, false->1`<br>
`<test2-><rgb:255 255 255 1920 1080, 3, 1000, true- false->`<br>
`<true->1`<br>
`<false->0`<br>
<br>
<br>
Desc.<br>
If true, continue running output.<br>
<br>
<br>
Settings:<br>
`RgbScaleLayout` from se.txt and Display settings->`Scale and layout (Make everything bigger)` from Desktop must match.<br>
(If `300%`, set `RgbScaleLayout: 3.00`)<br>
<br>
<br>
Get RGB:<br>
While 🖱 cursor focus is in db.txt, hover over whichever pixel and press `R+ESC` to get/print RGB data to db.txt. <br>
<br>
<br>
Run twice (default `333`ms in between).<br>
`<rgb:255 255 255, 2>` <br>
<br>
<br>
Run twice with `1000` milliseconds in between.<br>
`<rgb:255 255 255, 2, 1000>` <br>
<br>
<br>
Misc. continue regardless.<br>
`<rgb:255,255,255,1,333,>` <br>
<br>
<br>
Same signatures for `<RGB:>` `<app:>` `<App:>` `<ifcb:>` `<ift:>` .<br>
<span title="A+ESC">`<app: TITLE | TITLE, *, MS, T: F:>`</span><br>
`<ifcb: CLIPBOARD, *, MS, T: F:>`