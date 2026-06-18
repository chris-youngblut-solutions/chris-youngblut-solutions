# Christopher Youngblut

> **Framing.** One engineer building and operating AI infrastructure and forward-deployed tooling on hardware I provision and run myself — independently, as ^Loop Solutions. Remote (US).

**Portfolio → [chris-youngblut-solutions.github.io](https://chris-youngblut-solutions.github.io)** — interactive, built on my own design system; the projects and case studies below render there in full (with day/night theming).

## Public repositories

| Repo | What it is |
|------|------------|
| [opendbc-ag](https://github.com/chris-youngblut-solutions/opendbc-ag) | Agricultural CAN DBC library — ISO 11783 (ISOBUS) + a J1939 ag subset (2,690 PGNs, 76 tests, CI-gated). MIT. |
| [dbt-semantic-mcp](https://github.com/chris-youngblut-solutions/dbt-semantic-mcp) | A DuckDB + dbt medallion warehouse with a MetricFlow semantic layer, exposed to LLM clients over MCP. |
| [kpi-console](https://github.com/chris-youngblut-solutions/kpi-console) | A SvelteKit console that is an MCP client of dbt-semantic-mcp — every number sourced from the governed semantic layer. |
| [agentic-eval-harness](https://github.com/chris-youngblut-solutions/agentic-eval-harness) | An agent plan-act-observe loop over real tools, plus the harness that scores it across pluggable domain packs. |
| [gfx1150-bench](https://github.com/chris-youngblut-solutions/gfx1150-bench) | A reproducible llama.cpp benchmark harness + results for the AMD gfx1150 iGPU (ROCm / Vulkan). |
| [VoiceKB](https://github.com/chris-youngblut-solutions/VoiceKB) | Hold-to-talk local voice-to-text for Wayland/GNOME — no daemon, no network after model load. |
| [spec-renderer](https://github.com/chris-youngblut-solutions/spec-renderer) | A single-file, no-build renderer that compiles LLM-authored specs into self-contained HTML — forms and dashboards from one engine. |
| [okf-pack](https://github.com/chris-youngblut-solutions/okf-pack) | An OKF-compatible knowledge-context format with a bidirectional adapter (Rust), built to drop in as a hot-swappable Spaces pack. |

## Case studies

Written studies of the work — including systems not open-sourced — on the [portfolio site](https://chris-youngblut-solutions.github.io/writing):

- **[Spaces](https://chris-youngblut-solutions.github.io/writing/spaces)** — a configurable desktop platform that compartmentalizes a machine into Spaces that freeze and thaw (GNOME + Hyprland, shared core).
- **[A project-delivery pipeline (mapit → shipit)](https://chris-youngblut-solutions.github.io/writing/pipeline-methodology)** — a five-stage promotion pipeline implemented as tooling, from scoping to a signed public release.
- **[System cartography and knowledge graphs](https://chris-youngblut-solutions.github.io/writing/cartography-and-graphs)** — a wide-net mapping method plus two typed graphs over real corpora.
- **[RCA on a production enforcement model](https://chris-youngblut-solutions.github.io/writing/rca-enforcement-model)** — a repeatable root-cause-analysis program (methodology only; no platform-internal data).
- **[Two governance patterns](https://chris-youngblut-solutions.github.io/writing/governance-patterns)** — an adversarial review panel and access-as-code.
- **[Inference tuning on a handheld iGPU (gfx1150)](https://chris-youngblut-solutions.github.io/writing/gfx1150-inference)** — roofline analysis, an 8-model ROCm/Vulkan matrix, and a 2.43× speculative-decoding result.
- **[Industrial edge](https://chris-youngblut-solutions.github.io/writing/industrial-edge)** — a sprayer GPS-dropout diagnostic and a field curriculum, with the public CAN library behind them.

Also: **[How I co-author with Claude](https://chris-youngblut-solutions.github.io/coauthoring)** — the division of labor, and what stays a human decision.

## Contact

christopheryoungblut@gmail.com · [linkedin.com/in/chris-youngblut-solutions](https://linkedin.com/in/chris-youngblut-solutions)
