Every line in <span title="Database: c:\dna\db.txt">`db.txt`</span> is its own slot for 
`input:output` <span title="Minus sign for auto backspace">
`input-output`</span> <span title="Same as input:output">
`input>output`</span> <span title="Connect syntax">
`<input:>output`</span> or <span title="Connect syntax">
`<input->output`</span>.
<br>We'll use `test` for our <span title="==se.txt=====&#13;
Ignore_A-Z: 0&#13;
Ignore_0-9: 1&#13;
Ignore_Space: 1&#13;
Ignore_F1-F12: 1&#13;
Ignore_Arrows: 1&#13;
Ignore_Esc: 1&#13;
Ignore_Tab: 1&#13;
Ignore_Enter: 1&#13;
Ignore_Caps: 1&#13;
Ignore_LShift: 1&#13;
Ignore_RShift: 1&#13;
Ignore_LAlt: 1&#13;
Ignore_RAlt: 1&#13;
Ignore_LCtrl: 1&#13;
Ignore_RCtrl: 1&#13;
Ignore_GraveAccent: 1&#13;
Ignore_Minus: 1&#13;
Ignore_Equal: 1&#13;
Ignore_LBracket: 1&#13;
Ignore_RBracket: 1&#13;
Ignore_Backslash: 1&#13;
Ignore_Semicolon: 1&#13;
Ignore_Quote: 1&#13;
Ignore_Comma: 1&#13;
Ignore_Period: 1&#13;
Ignore_Forwardslash: 1&#13;
Ignore_Menu: 1&#13;
Ignore_NumPad: 1&#13;==========">`input`</span> (when `t` `e` `s` `t` is pressed) to pass our [`output`](https://github.com/dnaspider/dna/wiki/API "API").
<br><sub><sub>=====db.txt==========</sub></sub>
<br><span title="Use [:] in between Input:Output">`test:output`</span>
<br><sup><sup>===================</sup></sup>
<br><sub><sub>=====db.txt==========</sub></sub>
<br><span title="Use [-] in between i-o &#13;to auto backspace input">`test-output`</span>
<br><sup><sup>===================</sup></sup>
<br><sub><sub>=====db.txt==========</sub></sub>
<br><span title="Use [>] in between i>o &#13;which has same effect as i:o">`test>output`</span>
<br><sup><sup>===================</sup></sup>
<br><sub><sub>=====db.txt==========</sub></sub>
<br>`<--connect-->`
<br><span title="<i:>o">`<test:>:`</span>
<br><span title="<i->o">`<test->)`</span>
<br><span title="i-o">`test-<test:><test->`</span>
<br><sup><sup>===================</sup></sup>
<br>Add <span title="i:o &#13;i-o &#13;i>o &#13;i:>o &#13;i->o &#13;<i:>o &#13;<i->o">`input->output`</span> to db.txt and press ctrl+s to save.
<br>To run [`output`](https://github.com/dnaspider/dna/wiki/API "API") we must feed dnaspider.exe the input.
<br>Clear strand by pressing backspace a few times then 
<br>press `t` `e` `s` `t` in a text area for the effect.
<br>Toggling <span title="Right ctrl">`ctrl`</span> or <span title="break">`pause`</span> clears strand as well.
<br><sub><sub>=====dnaspider.exe=====</sub></sub>
<br><span title="The [t] key on the keyboard was pressed">`strand: t`</span>
<br><span title="The [e] key on the keyboard was pressed">`strand: te`</span>
<br><span title="The [s] key on the keyboard was pressed">`strand: tes`</span>
<br><span title="The [t] key on the keyboard was pressed">`strand: test`</span>
<br><span title="The input sequence [test] was found in the beginning of one of the lines in db.txt.&#13;Running trailing output...">`strand: *found*`</span>
<br><sup><sup>===================</sup></sup>&nbsp;<h1><a href="https://github.com/dnaspider/dna/releases" title="Get the latest dnaspider.exe release">`🕷`</a>[dnaspider.exe](https://github.com/dnaspider/dna/releases "Programmable keyboard software")</h1>
<!--
MADE IN USA
<br>-->