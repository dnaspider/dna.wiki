Database: `c:/dna/db.txt`
<br><br>Tip: Every line in db.txt is its own slot for `input:output` <span title="Minus sign for auto backspace">`input-output`</span> <span title="Same as input:">`input>output`</span> <span title="Connect syntax">`<input:>output`</span> or <span title="Connect syntax">`<input->output`</span>. We'll use `test` for our input (when `t` `e` `s` `t` is pressed) to pass our [`output`](https://github.com/dnaspider/dna/wiki/API "API").
<br>
<br><sub>`=====db.txt==========`</sub>
<br>`test:output`
<br>`test-output`
<br>`test>output`
<br>
<br>`<--connect-->`
<br>`<test:>1`
<br>`<test-><test:>2`
<br>`test:<test:><enter><,3000><test-><enter3><ctrl>a<ctrl->`
<br>`<--connect-->`
<br><sub>`======================`</sub>
<br><br>Tip: Add your custom `input:output` to db.txt and press ctrl+s to save. To run we must feed dnaspider.exe the input. Clear strand by pressing backspace a few times then press `t` `e` `s` `t` in a text area.
<br>
<br><sub>`=====dnaspider.exe=====`
<br>`strand: t`
<br>`strand: te`
<br>`strand: tes`
<br>`strand: test`
<br>`strand: *found*`
<br>`======================`
</sub>