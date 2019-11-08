Database: `c:/dna/db.txt`
<br><br>Tip: Every line in db.txt is its own slot for `input:output` <span title="Minus sign for auto backspace">`input-output`</span> <span title="Same as input:output">`input>output`</span> <span title="Connect syntax">`<input:>output`</span> or <span title="Connect syntax">`<input->output`</span>.
<br>We'll use `test` for our input (when `t` `e` `s` `t` is pressed) to pass our [`output`](https://github.com/dnaspider/dna/wiki/API "API").
<br><sub><sub>=====db.txt==========</sub></sub>
<br>`test:output`
<br><sup><sup>===================</sup></sup>
<br><sub><sub>=====db.txt==========</sub></sub>
<br>`test-output`
<br><sup><sup>===================</sup></sup>
<br><sub><sub>=====db.txt==========</sub></sub>
<br>`test>output`
<br><sup><sup>===================</sup></sup>
<br><sub><sub>=====db.txt==========</sub></sub>
<br>`<--connect-->`
<br>`<test:>:`
<br>`<test->)`
<br>`test-<test:><test->`
<br><sup><sup>===================</sup></sup>
<br>Tip: Add your custom `input:output` to db.txt and press ctrl+s to save.
<br>To run [`output`](https://github.com/dnaspider/dna/wiki/API "API") we must feed dnaspider.exe the input.
<br>Clear strand by pressing backspace a few times then press `t` `e` `s` `t` in a text area.
<br><sub><sub>=====dnaspider.exe=====</sub></sub>
<br><span title="The [t] key on the keyboard was pressed">`strand: t`</span>
<br><span title="The [e] key on the keyboard was pressed">`strand: te`</span>
<br><span title="The [s] key on the keyboard was pressed">`strand: tes`</span>
<br><span title="The [t] key on the keyboard was pressed">`strand: test`</span>
<br><span title="The input sequence [test] was found in the beginning of one of the lines in db.txt.&#13;Running trailing output...">`strand: *found*`</span>
<br><sup><sup>===================</sup></sup>