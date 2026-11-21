<p align="center">
  <img src="https://open-power-electronics.github.io/brand/openpe-mark.svg" width="72" height="72" alt="OpenPE">
</p>

<h1 align="center">OpenPE</h1>

<p align="center">
  <strong>AI-Native Power Electronics Engineer Workbench</strong><br>
  <a href="https://open-power-electronics.github.io/">Website</a> · Built on KiCad 10 · Apache-2.0
</p>

OpenPE is an open-source desktop studio where your AI agent works on the same schematic, PCB layout, 3D model and simulation as you. Your designs stay on your machine as native KiCad files.

![OpenPE desktop with the EMC Flyback layout open and transformer T1 selected](https://open-power-electronics.github.io/media/workspace.webp)

## What it does

- **One window for design and conversation.** Schematic, manual PCB layout, 3D Model CAD and native Source text sit beside your agent conversation.
- **Bring your own agent.** Codex, Claude Code and Cursor work through scoped tools. DeepSeek Harness and Pi propose changes that you review and apply.
- **Same commands for you and your agent.** Agent edits are ordinary transactions in one whole-project undo history.
- **Built-in plugins.** Layout Thermal (PCB temperature with Gmsh and Elmer), SPICE Simulation (ngspice 47 transient), EMC Analysis (layout geometry review), Layout Parasitics and PE Layout Skill. Your own JavaScript plugins run in a QuickJS sandbox with no native or network access.
- **No OpenPE cloud.** Projects stay on your disk as native `.kicad_pro`, `.kicad_sch` and `.kicad_pcb` files. Prompts go only to the AI provider you choose.

## Scope

Manual layout, no autorouter. ERC/DRC coverage is bounded and does not match full KiCad checks. EMC Analysis is a design review, not a compliance test.

## Platforms

Windows x64 · macOS arm64 · Linux x64 (glibc 2.41+)
