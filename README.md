# Ilyes Guers

**Systems & Game AI Engineer** — C++17 search engines, incremental NNUE self-play pipelines, game runtime tooling, and full-stack web/bot systems.

- **Live Browser Demo:** [UTTT Champion v3 — C++17 / WebAssembly NNUE Arena](https://ilyesguers.github.io/uttt-ai-engine/)

---

### Featured Engineering Projects

| Project | Domain & Architecture | Stack | Links |
| :--- | :--- | :--- | :--- |
| **[uttt-ai-engine](https://github.com/ilyesguers/uttt-ai-engine)** | Bitboard alpha-beta engine (`PVS + LMR + AVX2/FMA`) with an `int8`-quantized incremental **MegaNNUE** (`198→128→32→1`). Trained from scratch via batched PyTorch/CUDA self-play in **~1 hour** to **Top 21 CodinGame Legend League**. | `C++17` `PyTorch` `CUDA` `WASM` | [Repo](https://github.com/ilyesguers/uttt-ai-engine) · **[Live Arena](https://ilyesguers.github.io/uttt-ai-engine/)** |
| **[WiliExplorer](https://github.com/ilyesguers/WiliExplorer)** | Modular 60-file in-engine runtime inspector, 3D `ViewportFrame` model previewer, live property editor, and FPS/memory profiler for Roblox experiences. | `Luau` `Lua AST` | [Repo](https://github.com/ilyesguers/WiliExplorer) |
| **[DeepLantern](https://github.com/ilyesguers/DeepLantern)** | Procedural 3D mesh & texture-atlas generation pipeline with automated GitHub Actions QA validation and modular typed Luau HUD architecture. | `Python` `Luau` `GitHub Actions` | [Repo](https://github.com/ilyesguers/DeepLantern) |
| **[telegram-commerce-bot](https://github.com/ilyesguers/telegram-commerce-bot)** | Transactional digital commerce platform with **SQLAlchemy + PostgreSQL 16** persistence, atomic key fulfillment, idempotent Telegram Stars (`XTR`) ledger, and live Postgres CI tests. | `Python` `PostgreSQL` `SQLAlchemy` `CI` | [Repo](https://github.com/ilyesguers/telegram-commerce-bot) |
| **[telegram-miniapp-store](https://github.com/ilyesguers/telegram-miniapp-store)** | Full-stack Telegram Mini App commerce platform with dual Customer/Admin React SPAs, HMAC `initData` verification, and hardened API endpoints. | `React` `JavaScript` `Telegram SDK` | [Repo](https://github.com/ilyesguers/telegram-miniapp-store) |
| **[clash-royale-analytics](https://github.com/ilyesguers/clash-royale-analytics)** | Modular Clash Royale telemetry & deck-intelligence engine featuring 5-layer counter analysis, deck DNA archetype modeling, and `pytest` coverage. | `Python` `FastAPI` `Pytest` | [Repo](https://github.com/ilyesguers/clash-royale-analytics) |
| **[tma-security-scanner](https://github.com/ilyesguers/tma-security-scanner)** | Automated security auditing bot for Telegram Mini Apps scanning 36+ web, API, exposed-secret, and `initData` validation vulnerabilities with risk scoring. | `Python` `AppSec` `Telegram API` | [Repo](https://github.com/ilyesguers/tma-security-scanner) |

---

### Core Technical Stack

- **Systems, Search & Game AI:** C++17, Bitboards, Alpha-Beta (`PVS` / `LMR` / Transposition Tables), `AVX2`/`FMA` SIMD, Incremental `int8` NNUE, PyTorch & CUDA Self-Play RL, Emscripten / WebAssembly
- **Game Engineering & Asset Pipelines:** Luau, Roblox Engine UI & `ViewportFrame` 3D Tooling, Python Procedural Mesh & Texture-Atlas Generators, Lua Syntax/AST Validation
- **Backend, Databases & Web:** Python (`FastAPI`, `SQLAlchemy`, `psycopg`, `aiogram`, `pyTelegramBotAPI`, `pytest`), PostgreSQL 16, JavaScript / React (Telegram Mini Apps, Web Workers), MongoDB, Docker, GitHub Actions CI/CD, Railway
