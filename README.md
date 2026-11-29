<p align="center"><img src="src/banner.svg" alt="T-Crypt, Trevin Tindall: local AI, security operations, and the hardware they run on" width="100%"></p>

<p align="center">
  <a href="https://github.com/Phrourios"><img alt="Phrourios Security" src="https://img.shields.io/badge/founder-Phrourios_Security-4FD6CF?style=flat-square"></a>
  <a href="https://github.com/Phrourios-Labs"><img alt="Phrourios Labs" src="https://img.shields.io/badge/research-Phrourios_Labs-F7B83D?style=flat-square"></a>
  <a href="https://github.com/MalCap"><img alt="MalCap" src="https://img.shields.io/badge/steward-MalCap-2DD4BF?style=flat-square"></a>
  <a href="https://app.hackthebox.com/profile/204903"><img alt="Hack The Box" src="https://img.shields.io/badge/HTB-5H3LLKiller-9FEF00?style=flat-square&logo=hackthebox&logoColor=black"></a>
</p>

I build AI systems that a person can audit, and the security operations that prove they hold.
By day I am a senior systems engineer in MSP delivery, responsible for more than 80 client
environments, after 10 years in IT with the US Air Force. I also run a security firm, its research
lab, and an open-source endpoint project, all on a stack I built and run on my own hardware.

The rule across all of it: a human holds the approval gate, and every claim ships with the evidence
that proves it.

## Organizations

| | Organization | What it does |
| :-- | :-- | :-- |
| <img src="https://github.com/Phrourios.png" width="28" alt=""> | [**Phrourios Security**](https://github.com/Phrourios) · [phrourios.com](https://phrourios.com) | Veteran-owned security firm in Colorado. Offensive testing, detection and response, and advisory. Every finding carries the command, the output, the risk and the fix. |
| <img src="https://github.com/Phrourios-Labs.png" width="28" alt=""> | [**Phrourios Labs**](https://github.com/Phrourios-Labs) · [labs.phrourios.com](https://labs.phrourios.com) | The research division. Advanced ideas move from fiction toward measured reality, one gate at a time, from model to bench rig to external review. |
| <img src="https://github.com/MalCap.png" width="28" alt=""> | [**MalCap**](https://github.com/MalCap) · [malcap.org](https://malcap.org) | Community-driven, open-source endpoint security. It detects what an attack does, and every verdict names the rule that matched. Pre-release. |

## The stack

One environment, built from the GPU up. Each layer is a project I wrote or maintain.

```text
 SECURITY OPS     Phrourios engagements · MalCap endpoint · Strix-Recon · rea (reverse engineering)
      │
 AGENTS           hadal (harness) · skills-gate (skills) · cairn / oh-my-epiq (work tracking) · GATE (approval)
      │
 ROUTING          llama-swap (role aliases) · ModelHelm (local and frontier delegation over MCP)
      │
 GPU SCHEDULING   berth (who gets the card, and when)
      │
 INFERENCE        halocline · ninfer-4090 · strata · llama.cpp  (GGUF, sparse and dense, 262K context)
      │
 OBSERVABILITY    speculum · aether-grid · spectra (why a GPU workload runs the way it does)
      │
 HARDWARE         i9-14900K · RTX 4090 24 GB · 64 GB RAM · Proxmox cluster · Arch Linux + aphotic-hypr
```

## Featured

| Project | What it is |
| :-- | :-- |
| [berth](https://github.com/T-Crypt/berth) ![stars](https://img.shields.io/github/stars/T-Crypt/berth?style=flat-square&label=%E2%98%85) | GPU lease manager in Go. Chat, image and voice engines take turns on one card instead of crashing each other. |
| [aphotic-hypr](https://github.com/T-Crypt/aphotic-hypr) ![stars](https://img.shields.io/github/stars/T-Crypt/aphotic-hypr?style=flat-square&label=%E2%98%85) | Four identities, one desktop. Modular plugins, live hot-swapping, resource-aware Hyprland shell. |
| [bathyal](https://github.com/T-Crypt/bathyal) ![stars](https://img.shields.io/github/stars/T-Crypt/bathyal?style=flat-square&label=%E2%98%85) | Xbox Series X\|S to Windows compatibility layer in Rust. Reverse engineering at the binary level. |
| [replicator](https://github.com/T-Crypt/replicator) ![stars](https://img.shields.io/github/stars/T-Crypt/replicator?style=flat-square&label=%E2%98%85) | A sentence becomes a validated build program, an exact solid, a measured report and a STEP, DXF, STL or URDF file. |
| [halocline](https://github.com/T-Crypt/halocline) ![stars](https://img.shields.io/github/stars/T-Crypt/halocline?style=flat-square&label=%E2%98%85) | Sparse and dense Qwen4 models on one RTX 4090, tuned for sm_89. |
| [speculum](https://github.com/T-Crypt/speculum) ![stars](https://img.shields.io/github/stars/T-Crypt/speculum?style=flat-square&label=%E2%98%85) | Live monitor for a local LLM runtime: llama-swap, NInfer, Strata and more, on one page. |

## Projects by layer

<details open>
<summary><b>Agents and AI tooling</b></summary>

- [hadal](https://github.com/T-Crypt/hadal): a self-hosted agent harness, built for local models.
- [skills-gate](https://github.com/T-Crypt/skills-gate): one skill in front of all of them. A bank of agent skills behind a single gate, with lanes and a daily prune.
- [cairn](https://github.com/T-Crypt/cairn): a local-first engineering work system with verified execution state.
- [oh-my-epiq](https://github.com/T-Crypt/oh-my-epiq): a git-backed issue tracker with a terminal, a browser board and an agent MCP.
- [GATE](https://github.com/T-Crypt/GATE): a localhost control plane where a human decides every gate.
- [ModelHelm](https://github.com/T-Crypt/ModelHelm): delegates work across local and frontier models over MCP.
- [llm-tune](https://github.com/T-Crypt/llm-tune): an agent skill that tunes local LLM settings against measured evidence.
- [oh-my-pocket](https://github.com/T-Crypt/oh-my-pocket): Pi Pocket tuned for local models, on your machine or your phone. `fork`

</details>

<details>
<summary><b>GPU, inference and performance</b></summary>

- [berth](https://github.com/T-Crypt/berth): leases one consumer GPU across many inference engines.
- [halocline](https://github.com/T-Crypt/halocline): Qwen4 sparse and dense on one RTX 4090.
- [spectra](https://github.com/T-Crypt/spectra): architecture-aware GPU performance diagnosis, with the evidence attached.
- [speculum](https://github.com/T-Crypt/speculum) and [aether-grid](https://github.com/T-Crypt/aether-grid): live runtime metrics for local inference.
- [ninfer-4090](https://github.com/T-Crypt/ninfer-4090): Qwen3.8-27B on one RTX 4090 with a full 262K context. `fork`
- [strata](https://github.com/T-Crypt/strata): Qwen3.8-Flash-Next on consumer hardware in one step. `fork`
- [llama-swap](https://github.com/T-Crypt/llama-swap), [llama.cpp](https://github.com/T-Crypt/llama.cpp), [local-ai-registry](https://github.com/T-Crypt/local-ai-registry), [ComfyUI-QwenVL-Mod](https://github.com/T-Crypt/ComfyUI-QwenVL-Mod). `forks`

</details>

<details>
<summary><b>Security and reverse engineering</b></summary>

- [rea](https://github.com/T-Crypt/rea): reverse engineer anything with agents, from app behavior down to native binaries. `fork`
- [bathyal](https://github.com/T-Crypt/bathyal): a console-to-Windows compatibility layer built from binary analysis.
- [Strix-Recon](https://github.com/T-Crypt/Strix-Recon): LLM-driven reconnaissance for penetration tests.
- [secrets](https://github.com/T-Crypt/secrets): ffuf and fuzzing notes.
- Security research, detection engineering and the endpoint work live in the [Phrourios](https://github.com/Phrourios) and [MalCap](https://github.com/MalCap) organizations.

</details>

<details>
<summary><b>Desktop and infrastructure</b></summary>

- [aphotic-hypr](https://github.com/T-Crypt/aphotic-hypr), with [plugins](https://github.com/T-Crypt/aphotic-plugins), [themes](https://github.com/T-Crypt/aphotic-themes) and [pets](https://github.com/T-Crypt/aphotic-pets).
- [replicator](https://github.com/T-Crypt/replicator): specification to measured CAD output, driven by any OpenAI-compatible model.
- [Meraki-EOL-Manager](https://github.com/T-Crypt/Meraki-EOL-Manager): Meraki hardware lifecycle management.
- Private: the homelab runbooks, an M365 administration toolkit, and infrastructure-change impact mapping.

</details>

<details>
<summary><b>Toolchain</b></summary>

**AI and inference.** GGUF and quantized inference (IQ and Q4 quants, MoE and dense), GPU scheduling and VRAM budgeting, model routing, slot and context configuration, agent orchestration and multi-agent workflows, MCP servers, local and cloud interoperability over OpenAI and Anthropic compatible APIs, and task-level evals that decide which model earns which role. Claude Code, llama.cpp, llama-swap, Unsloth, PyTorch, CUDA.

**Security.** Penetration testing and recon, reverse engineering, detection engineering, incident response, Kali and BlackArch tooling. Methods: NIST SP 800-115, PTES, MITRE ATT&CK, OWASP.

<p>
  <img alt="Microsoft 365" src="https://img.shields.io/badge/Microsoft_365-D83B01?style=flat-square&logo=microsoft365&logoColor=white" />
  <img alt="Entra ID" src="https://img.shields.io/badge/Entra_ID-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" />
  <img alt="Cisco Meraki" src="https://img.shields.io/badge/Cisco_Meraki-67B346?style=flat-square&logo=ciscomeraki&logoColor=white" />
  <img alt="Palo Alto Networks" src="https://img.shields.io/badge/Palo_Alto-FA582D?style=flat-square&logo=paloaltosoftware&logoColor=white" />
  <img alt="Proxmox" src="https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="Tailscale" src="https://img.shields.io/badge/Tailscale-000000?style=flat-square&logo=tailscale&logoColor=white" />
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" />
  <img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=arch-linux&logoColor=white" />
  <img alt="Kali Linux" src="https://img.shields.io/badge/Kali-557C94?style=flat-square&logo=kalilinux&logoColor=white" />
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/Python-14354C?style=flat-square&logo=python&logoColor=white" />
  <img alt="C++" src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" />
  <img alt="QML" src="https://img.shields.io/badge/QML-41CD52?style=flat-square&logo=qt&logoColor=white" />
</p>

</details>

<details>
<summary><b>Archive</b></summary>

[worldsimulator](https://github.com/T-Crypt/worldsimulator) · [blackarch](https://github.com/T-Crypt/blackarch) · [hyprdots](https://github.com/T-Crypt/hyprdots) · [hyprland-layoutswitch](https://github.com/T-Crypt/hyprland-layoutswitch) · [github-readme-stats](https://github.com/T-Crypt/github-readme-stats)

</details>

<div align="center">
  <br>
  <a href="https://linkedin.com/in/trevin-tindall-483883213">LinkedIn</a> ·
  <a href="https://phrourios.com">phrourios.com</a> ·
  <a href="https://app.hackthebox.com/profile/204903">Hack The Box</a> ·
  <a href="https://www.hackerrank.com/trevintindall">HackerRank</a>
  <br>
  <sub>Ask me about local inference, agent harnesses, security operations, Proxmox, or aphotic-hypr.</sub>
  <br><br>
  <img src="https://komarev.com/ghpvc/?username=t-crypt&label=profile%20views&color=29E8F7&style=flat-square" alt="profile views" />
</div>
