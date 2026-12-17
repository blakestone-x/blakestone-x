I spent years in commercial HVAC/R operations: the books, the trucks, the dispatch board, then service across several states. Now I'm head of IT at the same kind of company and I build its software.

I'm not a traditional engineer. I write the design and the rules, agents write most of the code, and I check it against the job it has to do. The dispatch board, the 3D store models and the coverage map at [blakestone-x.github.io](https://blakestone-x.github.io) were all made that way.

## Working with agents

If you only try one, start with [Prebrief](https://github.com/blakestone-x/prebrief). Its [offline demo](https://github.com/blakestone-x/prebrief/blob/main/examples/quickstart.py) shows what a reviewer gets when it joins a project, what happens when nothing changes, and what it gets when someone makes a new decision. No model or API key needed.

- [Engram](https://github.com/blakestone-x/engram) keeps notes across sessions in Markdown you can read and edit.
- [Lane Manager](https://github.com/blakestone-x/lane-manager) puts independent Claude Code sessions side by side in one terminal, each with its own working directory and history.
- [jev-mcp](https://github.com/blakestone-x/jev-mcp) lets an agent ask Jev to pick from a fixed set of answers instead of generating text.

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
