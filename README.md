THE EDEN PROJECT — Unified 500-Word Blueprint (Codex Context Reference)

The EDEN Project is a fully integrated 4-workspace system built to unify model creation, tuning, diagnostics, deployment, and conversational testing inside a private, self-contained environment. Everything runs on a black-glass UI foundation accented with white, old gold, and emerald green highlights, giving the entire system a premium, high-clarity control-deck identity.

The platform consists of four core environments: EDEN IDE, EDEN STUDIO, EDEN TRIAGE, and EDEN CHAT. All four are connected internally through IPC channels, secure data roots, shared versioning layers, HF sync endpoints, and EDEN’s unified model registry.

1. EDEN IDE — Build Engine + Electron Orchestrator

The IDE is the heart of the system where developers run builds, generate artifacts, manage scripts, and work directly with EDEN’s Node/TypeScript codebase. The IDE includes toolbox-ready scripts, uv-managed Python utilities, secure HF CLI integration, and cross-platform Node toolchains. It outputs all build assets into the shared EDEN vault so Studio, Triage, and Chat pick up changes instantly. The IDE deploys to Hugging Face via CLI (eden studio deploy) and is responsible for compiling the IPC host, renderer, and model runtime engines.

2. EDEN STUDIO — Tuning, Previews, Live HF Sync

Studio is the performance-crafting environment. It handles:

Fine-tuning controls (vernacular, tone, pitch, age, timbre).

Lighting + motion systems (Gaussian, stage, nocturne, handheld).

Dual/live preview crucible with single/split/grid modes.

Preset manager (persisted inside EDEN vault).

Ollama Bridge for quick performer swapping.

TrendStream (live pulls of HF models + spaces).

HF Status Bar for latency/drift/version checks.

Dialogue Test + Quick Health (ET-K hooks).

Studio saves snapshots + previews to the same shared data domain as EDEN CHAT and EDEN TRIAGE. All outputs feed upward to Triage for governance and sideways to Chat for persona evaluation.

3. EDEN TRIAGE — Governance, Repair, Model Oversight

Triage is the diagnostic and verification layer. It ingests previews, benchmarks, HF sync states, drift data, ET-K health checks, and model deltas. It visually exposes version comparisons, governance warnings, and repair suggestions. It also issues HF-safe deployments by verifying Studio outputs before greenlighting them to Hugging Face.

Triage must always read the same local vault that Studio writes to. The system ensures this by centralizing paths in the EDEN userData root.

4. EDEN CHAT — Private Local Model Playground

EDEN Chat allows encrypted, offline testing across GGUF, Ollama, HF snapshots, and custom directories. Features include:

Multi-model conversation (solo, A/B, grid).

Persona sculptor syncing with Studio.

Live Signal Mirror (CPU/RAM/TPS/queue depth).

Import flows: import-hf, import-ollama, convert.

Benchmarks & comparison grids.

Every Chat action writes a transcript + metrics snapshot back into the EDEN vault so Studio and Triage stay synchronized.

5. Connectivity + Versioning Loop (Core Logic)

IDE builds the engine → Studio consumes it → Triage validates outputs → Chat tests persona behavior.

HF sync flows both ways: Studio pushes, Triage verifies, Chat imports.

Version drift, timestamps, and model metadata persist across all four workspaces.

The CLI mirrors the full loop:

eden studio <sync-hf/deploy/test>

eden chat <load/chat/compare/benchmark/import>

This ensures a single source of truth across all EDEN systems.edenstudio
