# Local LLM Benchmarks on a Mac mini M4 (32 GB) — what actually runs on Apple Silicon

Field notes from six months of running **local LLMs, image generation models and a
music-analysis model** on a Mac mini M4 with 32 GB unified memory: decode speed
(tokens/sec), prefill cost, quality scores, memory fit, and the dead ends.
Every number on the page is measured, and the scripts and raw JSON are in this repo.

**📖 Read the report:** https://rachokthebot-dev.github.io/local-llm-benchmarks-mac-m4/
**🔬 Bench scripts + raw data:** [`bench/`](bench/)

[![Local models benchmark report: decode tokens per second for 3B-active MoE models on a 32 GB Mac mini](docs/screenshots/report.webp)](https://rachokthebot-dev.github.io/local-llm-benchmarks-mac-m4/)

## What the report covers

1. **Executive summary** — which models we kept, per slot
2. **Hardware and constraints** — M4, 32 GB unified memory, ~120 GB/s bandwidth
3. **General-purpose LLMs** — reasoning, vision, long documents, tool calling (Qwen, Gemma, GLM, Nemotron)
4. **Image generation** — FLUX.2 Klein 4B / 9B on MLX
5. **Music analysis** — SongFormer vs audio LLMs for song structure
6. **Watchlist** — models to re-test
7. **The performance ceiling, explained** — why memory bandwidth caps tokens/sec
8. **Methodology and caveats**

## Reproducing the benchmarks

See [`bench/README.md`](bench/README.md) for the run-it-yourself commands.
Hardware target: Mac mini M4, 32 GB. Runtimes: rapid-mlx 0.4.2 and Ollama 0.30.4 (MLX backend).

## Repository layout

| Path | What it is |
|---|---|
| [`index.html`](index.html) | The full benchmark report, self-contained, no build step, served by GitHub Pages |
| [`bench/`](bench/) | Every script that produced a number on the page, plus raw `*.json` outputs and markdown reports |

## Snapshot date

This is a **June 2026** snapshot. Model releases move fast; check the date on
the page before relying on a ranking.

## License

MIT, see [`LICENSE`](LICENSE).
