# Arta

I build Windows desktop tools in Rust and contribute fixes to open-source software.

[![Rust](https://img.shields.io/badge/Rust-24292F?logo=rust&logoColor=white)](https://github.com/ARTA-MA/Harvester) [![Windows desktop](https://img.shields.io/badge/Windows%20desktop-0969DA)](https://github.com/ARTA-MA/Harvester/blob/main/docs/ui-2.0.md) [![Harvester releases](https://img.shields.io/badge/Harvester-releases-0969DA)](https://github.com/ARTA-MA/Harvester/releases) [![WinRust PR 846 merged](https://img.shields.io/badge/WinRust%20%23846-merged-8250DF)](https://github.com/Lemxy/WinRust/pull/846)

## Featured project · Harvester

[Harvester](https://github.com/ARTA-MA/Harvester) is a Windows desktop app that reads on-screen loot and filters Clash of Clans multiplayer bases against configurable targets.

[Dashboard walkthrough](https://github.com/ARTA-MA/Harvester/blob/main/docs/ui-2.0.md) · [Releases](https://github.com/ARTA-MA/Harvester/releases)

<details>
<summary><strong>Explore the Harvester dashboard</strong></summary>

The demo uses a simulated game window. Harvester skips the first base because it misses the gold target, then pauses when both targets are met.

[![Harvester dashboard paused on a match, with both resource targets met](https://raw.githubusercontent.com/ARTA-MA/Harvester/v2.0.0/media/scouting-session.png)](https://github.com/ARTA-MA/Harvester/blob/main/docs/ui-2.0.md#follow-the-search-in-the-demo)

[Watch the short animated demo](https://raw.githubusercontent.com/ARTA-MA/Harvester/main/docs/media/harvester-2.0-match-50fps.gif) · [See the dashboard guide](https://github.com/ARTA-MA/Harvester/blob/main/docs/ui-2.0.md)

</details>

## Open-source contribution · WinRust

[Preserve the keyboard layout selected in the language picker](https://github.com/Lemxy/WinRust/pull/846) fixed a focus-change bug that could undo the selected layout. The fix was tested on Windows and merged into WinRust's main branch.

<details>
<summary><strong>How the WinRust fix was verified</strong></summary>

- Reproduced the layout switching back after focus returned to the original window.
- Checked that the selected layout persisted and that a different window taking focus did not receive the stale request.
- Ran the Windows build, lint, and test suite. [See the PR and verification notes](https://github.com/Lemxy/WinRust/pull/846).

</details>
