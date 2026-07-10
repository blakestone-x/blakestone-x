Most AI agents are amnesiacs. Every session starts from zero, and for an agent you work with every day, that's the ceiling.

I build memory and orchestration systems that fix it. The design borrows from human memory: working, episodic, semantic, and procedural tiers, with consolidation that runs like sleep. Memory that gets used gets stronger. Memory that doesn't decays out. The forgetting is the feature.

I came to engineering through operations: accounting, fleet, dispatch, and multi-state service leadership in commercial HVAC/R. I build for the operation I used to run, so what ships has already been proven where it has to work.

A model is a calculator. A model with memory, pointed at a domain by someone who knows the domain, is a colleague. The memory is the difference.

Here:

- [engram](https://github.com/blakestone-x/engram): agent memory with an MCP server
- [windlass](https://github.com/blakestone-x/windlass): looped orchestration of Claude Code sessions against machine-checkable success criteria
- [lane-manager](https://github.com/blakestone-x/lane-manager): concurrent Claude Agent SDK orchestration
- [crowsnest](https://github.com/blakestone-x/crowsnest): agent-fleet monitoring (Tauri + Rust + React)
- [burnrate](https://github.com/blakestone-x/burnrate): Claude Code usage dashboard (Python, stdlib only)
