# OutilsIA: native Rust apps for local AI

**OutilsIA** publishes free desktop applications, written in Rust, to choose a machine, prepare it for local AI, put models to work and track the costs. It is the software brand of [ScoreZenith](https://scorezenith.com), developed by Chris Drakkeng in France.

Website: **https://outilsia.fr** · Versions: [outilsia.fr/versions](https://outilsia.fr/versions) ([JSON](https://outilsia.fr/versions.json))

## The applications

| Application | What it does | Public version | Systems | Licence |
|---|---|---|---|---|
| [Local Cockpit](https://outilsia.fr/scanner-ia-local) | Scans the PC and Ollama, ranks compatible models, installs one after confirmation, benchmarks it | 0.1.1-beta | Windows x64, Linux | Source visible here, no open-source licence |
| [Maestro](https://outilsia.fr/maestro) | Makes Ollama models and Claude, Codex or Grok CLI sessions work as a team, with your tests deciding the result | 0.7.1 public preview | Windows 11 (WSL for cloud sessions), Linux | Free to use |
| [SiliconCote](https://outilsia.fr/telecharger-siliconcote) | Collects and dates AI hardware prices on your computer, composes a machine around the parts you own | 0.4.5 experimental preview | Windows x64, Linux x64 | MIT |
| [Accord](https://outilsia.fr/telecharger-accord) | **New** — Unifies, measures (tokens & HTTP), cleans zombies and syncs MCP servers across Windows & WSL CLIs, with 5-tool meta-MCP | 0.4.0 | Windows x64, Linux x64 | Free to use |
| [Cadence](https://outilsia.fr/telecharger-cadence) | Tracks 6 AI CLIs (Codex, Claude Code, Grok, Antigravity, OpenCode, Cursor), 7-tool MCP router, subscriptions & budgets locally | 0.2.0 | Windows x64, Linux x64 | Free / Pro |
| [ScoreBot](https://outilsia.fr/telecharger-scorebot) | Audits the SEO foundations and readability of your sites | 0.2.0 beta | Windows x64, Linux x86_64 | MIT |
| [Vintage AI Studio](https://outilsia.fr/vintage-ai-studio) | Draws and composes for Amiga, prepares Atari ST visuals, builds bootable Amiga disks | 0.1.0 | Windows x64 | MIT |

Downloads and SHA-256 checksums: **https://outilsia.fr/telecharger**. Windows executables are not Authenticode-signed; [verify a download](https://outilsia.fr/verifier-telechargement).

Release pages: [outilsia-accord](https://github.com/drakkB/outilsia-accord) · [outilsia-cadence](https://github.com/drakkB/outilsia-cadence) · [outilsia-local-cockpit](https://github.com/drakkB/outilsia-local-cockpit) · [outilsia-maestro](https://github.com/drakkB/outilsia-maestro) · [outilsia-siliconcote](https://github.com/drakkB/outilsia-siliconcote)

Also available as web tools: [MemoryForge](https://outilsia.fr/memoryforge) and [PromptForge](https://outilsia.fr/promptforge).

## Public MCP server

A read-only MCP server with 15 tools answers hardware, model and upgrade questions:

```
https://outilsia.fr/mcp
```

No authentication. Listed in the official MCP Registry as `fr.outilsia/local-ai-advisor`.

## Dated measurements

Measurements are published with their date, machine and limits, on one RTX 4080 SUPER 16 GB bench. They are not universal speed claims.

- Hermes 3 8B: 118.5 tok/s (27 July 2026) and 113.3 tok/s (17 October 2026), with 4.5 tok/s the same day when other applications already held the VRAM.
- [Local model calibration](https://outilsia.fr/blog/calibration-modeles-locaux-2026): six models report 74.8 % to 95.3 % average confidence and succeed on 0 % to 39.1 % of their moves. Raw files are provided.
- [All measurements](https://outilsia.fr/nos-mesures-reelles) · [Test protocol](https://outilsia.fr/protocole-mesures)

## What is in this repository

- `local-cockpit-app/`: Local Cockpit desktop client (Rust and Tauri), state of 29 July 2026, with its verification scripts and documentation.
- `outilsia-chatgpt-app/`: the MCP server and its ChatGPT app.

The code here is published for reading and verification, under no open-source licence. Datasets such as Dragon Labyrinth are released under CC-BY 4.0. Security reports: see [SECURITY.md](SECURITY.md).

---

OutilsIA is the software brand of [ScoreZenith](https://scorezenith.com). Not affiliated with outilsia.com.
