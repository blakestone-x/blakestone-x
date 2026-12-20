I spent years in commercial HVAC/R operations: the books, the trucks, the dispatch board, then service across several states. Now I'm head of IT at the same kind of company and I build its software.

I'm not a traditional engineer. I write the design and the rules, agents write most of the code, and I check it against the job it has to do. The dispatch board, the 3D store models and the coverage map at [blakestone-x.github.io](https://blakestone-x.github.io) were all made that way.

## Start here

**Same edit count. Different mistake.** In the [Jev speech lab](https://github.com/blakestone-x/jev-mcp/blob/14084d48e9bf5e53aad210d04054b46100ccaaf7/examples/glossary/counterfactual.html), choose **Download raw file**, open the saved HTML, then select **Load fictional phrase audit** and expand **case-05**. The decoder's first pick and both glossary picks each make one word edit, but each glossary pick adds a watched phrase absent from the reference. [Reproduce it from the Python CLI](https://github.com/blakestone-x/jev-mcp/blob/14084d48e9bf5e53aad210d04054b46100ccaaf7/examples/glossary/counterfactual.md#check-what-an-equal-edit-count-can-hide). No audio, model, or API key needed.

**What if the result arrives after a retake?** Use **Download raw file** on the [Jev photo-retake demo](https://github.com/blakestone-x/jev-mcp/blob/ea0db0322e06315c9adc15a15e3bff14fb3031eb/examples/photo-retake/fictional-comparison.html), open the saved HTML, then choose **Inspect event 6**. The same fictional reply marks the slot ready in one replay and leaves the newer capture pending in the other. Both runs finish unready, so the final status alone misses the difference. [Reproduce the comparison](https://github.com/blakestone-x/jev-mcp/blob/ea0db0322e06315c9adc15a15e3bff14fb3031eb/examples/photo-retake/README.md#compare-the-release-gate-with-a-slot-only-baseline). No real photos or model calls.

**See what the next agent gets when it joins.** Run the [Prebrief quickstart](https://github.com/blakestone-x/prebrief/blob/749a0e3349251a70ab59f5d8fc1201c7d6ccee91/README.md#try-it-in-a-few-minutes). It shows the first briefing, no repeat when nothing changed, and the next update after a decision. It uses a temporary local database and doesn't need a model or API key.

## Other agent tools

- [Engram](https://github.com/blakestone-x/engram) keeps notes across sessions in Markdown you can read and edit.
- [Lane Manager](https://github.com/blakestone-x/lane-manager) puts independent Claude Code sessions side by side in one terminal, each with its own working directory and history.

## Other projects

- [Quill](https://github.com/blakestone-x/quill) is a Windows notepad with split panes and a calculator that works as you type.
- [Aurora](https://github.com/blakestone-x/aurora) maps each LED to its position inside a PC case so a single wave can travel across nine fans and the pump.
- [buildornot](https://github.com/blakestone-x/buildornot) takes a side project idea, finds similar tools, and gives you the case for and against building it.

## Small offline tools

### Choose a first run

- **In your browser: can three signs share one letter kit?** Open [Tile Truce's demo file](https://github.com/blakestone-x/tile-truce/blob/57804816d99f5763e3407dc44fd97b7026c624c5/demo.html) on GitHub, use **Download raw file**, then open it locally. Switch from five Es to four to see exactly which tile is missing.
- **In your browser: does everything line up at once?** Download [One Shift's HTML file](https://github.com/blakestone-x/one-shift/blob/41c0fb5edd81b370dc10b73842aee7bdb1f9c04a/index.html) the same way. Switch from **Pairwise only** to **Common fit** to see why fitting each peg separately doesn't prove the plate fits.
- **At a terminal: which narration lines need a new take?** Run [Whole Take's Python example](https://github.com/blakestone-x/whole-take/blob/bf3cc357a163c0d8c87036023d1692751bcd799d/README.md#try-it-offline). Every line is covered, but two approved clips overlap. It gives you the two lines to record again, without opening an audio file.

### Browse by task

**Review a change**
- [Decision Delta](https://github.com/blakestone-x/decision-delta/blob/e3908d2fd224372737a427d5dc6abe2ed1c425bc/README.md#try-it) compares recorded decisions by case ID, so unchanged totals don't hide individual flips.
- [Test Receipt](https://github.com/blakestone-x/test-receipt/blob/9b1dbc93d60bf891ee4187cbb1ad3f6806ac7159/README.md#try-it) checks JUnit reports against an expected test list to catch a passing run that missed a test.

**Check a report**
- [Clock Fold](https://github.com/blakestone-x/clock-fold/blob/c7b3bd87a167119494707efaa1aca0c1f1f9109b/README.md#try-it) shows both UTC candidates for a repeated local hour and flags times that never occurred.
- [Count Window](https://github.com/blakestone-x/count-window/blob/0c7c016307f9792c86176581b190984b341c7135/README.md#try-it) checks totals and percentage changes without mistaking a missing day for a measured zero.

**Plan a fit or a move**
- [One Shift](https://github.com/blakestone-x/one-shift/blob/41c0fb5edd81b370dc10b73842aee7bdb1f9c04a/README.md#try-it) checks whether one sideways shift lines up a craft plate with every peg without turning it.
- [Bin Rehearsal](https://github.com/blakestone-x/bin-rehearsal/blob/0f3a6b5f166c57d69ef1012edfdea28646334e83/README.md#try-it-offline) makes a printable shelf move card and uses one empty staging spot to break a cycle.
