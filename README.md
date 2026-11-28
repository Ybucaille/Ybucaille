<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img src="assets/header-dark.svg" width="100%" alt="Two pixel crabs, an original and a rebuild, compared cell by cell until the diff goes dark: frame 2710/2710, identical. Yann Bucaille. I direct AI agents. Tests decide.">
</picture>

</div>

I'm 23, I'm based in France, and I haven't written most of my code by hand for a while.
I design systems projects, break them into steps an agent can finish, and decide when a
step is done by checking it against something that can't be argued with: the original
binary, a reference tool, a test suite.

## Proof, not promises

<p align="center">
<a href="https://github.com/Ybucaille/nativ64#gh-dark-mode-only"><img src="assets/cards/nativ64-dark.svg" width="49%" alt="nativ64: Windows host APIs rewritten natively on Linux in Rust. 476 of 697 Windows functions it needs already rewritten natively, each tested on its own. An Xbox Series title boots, shows its setup screens and plays its intro video natively, no Wine, no Proton."></a><a href="https://github.com/Ybucaille/nativ64#gh-light-mode-only"><img src="assets/cards/nativ64-light.svg" width="49%" alt="nativ64: Windows host APIs rewritten natively on Linux in Rust. 476 of 697 Windows functions it needs already rewritten natively, each tested on its own. An Xbox Series title boots, shows its setup screens and plays its intro video natively, no Wine, no Proton."></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/cards/openkao2-dark.svg"><img src="assets/cards/openkao2-light.svg" width="49%" alt="OpenKao2, private: clean-room Rust reimplementation of the Kao the Kangaroo: Round 2 engine. Replays bit-identical to the original executable over 2,710 frames; 18,488 physics contacts match to the bit."></picture>
</p>

<p align="center">
<a href="https://github.com/Ybucaille/aegis#gh-dark-mode-only"><img src="assets/cards/aegis-dark.svg" width="49%" alt="aegis: radiation-tolerant CubeSat firmware in Rust no_std. Survives 20,000 injected faults, in simulation."></a><a href="https://github.com/Ybucaille/aegis#gh-light-mode-only"><img src="assets/cards/aegis-light.svg" width="49%" alt="aegis: radiation-tolerant CubeSat firmware in Rust no_std. Survives 20,000 injected faults, in simulation."></a>
<a href="https://github.com/Ybucaille/c2pa-strip#gh-dark-mode-only"><img src="assets/cards/c2pa-strip-dark.svg" width="49%" alt="c2pa-strip: removes C2PA Content Credentials from JPEG, PNG and WebP without touching a pixel, checked against the official c2patool."></a><a href="https://github.com/Ybucaille/c2pa-strip#gh-light-mode-only"><img src="assets/cards/c2pa-strip-light.svg" width="49%" alt="c2pa-strip: removes C2PA Content Credentials from JPEG, PNG and WebP without touching a pixel, checked against the official c2patool."></a>
</p>

<p align="center">
<a href="https://github.com/Ybucaille/debian-rebuild#gh-dark-mode-only"><img src="assets/cards/debian-rebuild-dark.svg" width="49%" alt="debian-rebuild: a hardened Debian 13 server built by script on KVM, destroyed and rebuilt in one command, then 22 tests. Lynis 84/100."></a><a href="https://github.com/Ybucaille/debian-rebuild#gh-light-mode-only"><img src="assets/cards/debian-rebuild-light.svg" width="49%" alt="debian-rebuild: a hardened Debian 13 server built by script on KVM, destroyed and rebuilt in one command, then 22 tests. Lynis 84/100."></a>
<a href="https://github.com/search?q=author%3AYbucaille+is%3Apr+is%3Amerged+-user%3AYbucaille&type=pullrequests#gh-dark-mode-only"><img src="assets/cards/upstream-dark.svg" width="49%" alt="Upstream: merged pull requests in uutils/coreutils (the Rust coreutils Ubuntu ships), Xbox2Windows shader translation and VaporStow."></a><a href="https://github.com/search?q=author%3AYbucaille+is%3Apr+is%3Amerged+-user%3AYbucaille&type=pullrequests#gh-light-mode-only"><img src="assets/cards/upstream-light.svg" width="49%" alt="Upstream: merged pull requests in uutils/coreutils (the Rust coreutils Ubuntu ships), Xbox2Windows shader translation and VaporStow."></a>
</p>

<sub>Clean-room and interoperability work only: no game files, no proprietary code, you bring your own copy.</sub>

Also around: [livequill](https://github.com/Ybucaille/livequill) (edit a local site by asking any model),
[le-son-du-doute](https://github.com/Ybucaille/le-son-du-doute) (hear a local LLM hesitate, note by note),
[woofer](https://github.com/Ybucaille/woofer) (audio-reactive Wayland wallpaper),
[NexusOS](https://github.com/Ybucaille/NexusOS) (an Arch derivative built around local models).

And one I keep to myself: **Nexus** (<picture><source media="(prefers-color-scheme: dark)" srcset="assets/redacted-dark.svg"><img src="assets/redacted-light.svg" height="20" align="top" alt="classified"></picture>).

## How I work

The agents type. I decide what gets built, how it gets checked, and when it's wrong.

This page is an example. Claude drew every SVG on it, but the brief was mine and so were
the corrections: I asked for real mockups instead of descriptions, turned the first
kangaroo down twice, swapped a plain project table for these cards, and noticed that the
animations would be over before anyone scrolled down to see them. Same model, same prompt,
no me: you'd be scrolling past a markdown table right now.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/session-dark.svg"><img src="assets/session-light.svg" width="100%" alt="The session that built this page, as a two-pane terminal: on the left I give the direction (real mockups, redo the kangaroo, cards instead of a table, loop the animations, tone down the redaction), on the right a Sonnet worker logs each step it runs and each check that passes or fails."></picture>

- **I write the spec and the check, agents write the code.** A step isn't done when it compiles,
  it's done when the oracle says so.
- **Short sessions, one handoff file.** Every session starts cold from a single `HANDOFF.md`
  and leaves it rewritten for the next one, so nothing lives only in a context window.
- **Workers execute, I review.** Cheaper models run the build-test-fix loops and report in a
  few lines; I read the report and run one verification myself.
- **Night loops.** Autonomous steps keep going overnight and stop on anything that needs a
  human decision.

Side project: I publish the method as **Le Relais** (in French), with a free starter guide.

<p align="center">
<a href="https://ko-fi.com/pivuche#gh-dark-mode-only"><img src="assets/cards/kofi-dark.svg" width="98%" alt="Le Relais, my method packaged for Claude Code, on Ko-fi. Measured on my own sessions: a session that delegates the code ends around 80 to 130k tokens, one that does everything itself climbs to 215 to 344k. Free starter guide in French: Bien démarrer avec Claude."></a><a href="https://ko-fi.com/pivuche#gh-light-mode-only"><img src="assets/cards/kofi-light.svg" width="98%" alt="Le Relais, my method packaged for Claude Code, on Ko-fi. Measured on my own sessions: a session that delegates the code ends around 80 to 130k tokens, one that does everything itself climbs to 215 to 344k. Free starter guide in French: Bien démarrer avec Claude."></a>
</p>

## Open to

- **Roles** in systems engineering, Rust, or AI agent tooling
- **Freelance** work in the same areas
- **Contributors** on nativ64: [good first issues](https://github.com/Ybucaille/nativ64/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

Reach me on [LinkedIn](https://www.linkedin.com/in/yann-bucaille-235057230/) or at [bucaille.yann14@icloud.com](mailto:bucaille.yann14@icloud.com).

Portfolio: [ybucaille.github.io](https://ybucaille.github.io)
