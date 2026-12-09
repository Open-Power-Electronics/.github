<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Open-Power-Electronics/.github/main/profile/brand/openpe-lockup-dark.png">
    <img src="https://raw.githubusercontent.com/Open-Power-Electronics/.github/main/profile/brand/openpe-lockup.png" alt="OpenPE" width="350">
  </picture>
</h1>

<p align="center"><strong>AI-Native Workbench for Power Electronics Engineer</strong></p>

<p align="center">
  <a href="https://open-power-electronics.github.io/">Website</a> ·
  <a href="https://github.com/Open-Power-Electronics/OpenPE">Source code</a> ·
  <a href="https://github.com/Open-Power-Electronics/OpenPE/releases">Download</a> ·
  <a href="https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/README.md">Documentation</a> ·
  <a href="https://github.com/Open-Power-Electronics/OpenPE/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

OpenPE is an open-source desktop workbench for power-electronics design. Schematic, Layout, Assembly and Source share one local KiCad 10 project and one undo history beside an optional Agent conversation. [Supported project formats](https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/FORMAT.md)

![OpenPE with the EMC Flyback PCB layout open and transformer T1 selected](https://raw.githubusercontent.com/Open-Power-Electronics/OpenPE/main/assets/readme/workspace.webp)

## What you can do

- **Design circuits and boards.** Edit hierarchical schematics, synchronize packages and nets into Layout, and place and route the PCB manually. [Schematic hierarchy](https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/FORMAT.md#schematic-hierarchy)
- **Draw components and assemblies.** Create custom symbols, footprints and STEP models. Inspect the populated board in 3D and model and export an enclosure as STEP. [Layout and Assembly](https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/LAYOUT.md)
- **Check and export designs.** Run read-only ERC, DRC and Assembly Rule Check (ARC). Export supported Gerber X2, Excellon and board-outline DXF files. [Design rules](https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/DESIGN-RULES.md) · [Manufacturing export](https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/FORMAT.md#manufacturing-export)
- **Analyze the project.** Run ngspice transients, estimate steady-state PCB temperatures, extract layout parasitics, analyze DC voltage drop and review PCB geometry for EMC risks. [Analysis documentation](https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/README.md)
- **Connect an Agent.** Compatible installations of Codex, Claude Code, DeepSeek Harness and Pi use scoped tools on the open project. Manual editing and supported simulation work without an Agent. [Agent tools](https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/API.md#agent-tools)

## Install

OpenPE is available for Windows x64, macOS arm64 and Linux x64 (glibc 2.41 or newer). Find installers and the changes in each beta on [GitHub Releases](https://github.com/Open-Power-Electronics/OpenPE/releases). See the [installation guide](https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/DEVELOPMENT.md#install-the-app) for system requirements and first launch.
