# OpenVerifiableLLM System Architecture & Technical Design Document

This document provides a comprehensive technical reference for the architecture, system design, deterministic training loop, cryptographic provenance chain, formal specifications, and architectural trade-offs of **OpenVerifiableLLM** (`v1.1.0`), an open-source verifiable LLM project by **AOSSIE-Org** where every training step can be recomputed bit for bit on matching hardware.

---

## Table of Contents

1. [Executive Summary & Core Principles](#1-executive-summary--core-principles)
2. [High-Level System Architecture](#2-high-level-system-architecture)
3. [Core Subsystems & Component Breakdown](#3-core-subsystems--component-breakdown)
   - 3.1 [Verifiable Training & Replay Engine (`simple/ovl.py`)](#31-verifiable-training--replay-engine-simpleovlpy)
   - 3.2 [Model Architecture & Determinism Controls (`simple/model.py`)](#32-model-architecture--determinism-controls-simplemodelpy)
   - 3.3 [Prepared Data Stream & Seeding (`simple/data.py`)](#33-prepared-data-stream--seeding-simpledatapy)
   - 3.4 [RFC 3161 Timestamp Anchoring (`simple/stamp.py`)](#34-rfc-3161-timestamp-anchoring-simplestamppy)
   - 3.5 [Per-Article Membership Proofs & LOO Fork Evaluation (`simple/proof.py`, `simple/loo_eval.py`)](#35-per-article-membership-proofs--loo-fork-evaluation-simpleproofpy-simpleloo_evalpy)
   - 3.6 [Lean 4 Formal Specification (`spec/`)](#36-lean-4-formal-specification-spec)
   - 3.7 [Static Evidence Frontend (`frontend/`)](#37-static-evidence-frontend-frontend)
4. [Data Architecture & Schema Specifications](#4-data-architecture--schema-specifications)
   - 4.1 [Prepared Stream Layout (`tokens.u16`, `mask.u8`, `documents.jsonl`, `stream.json`)](#41-prepared-stream-layout-tokensu16-masku8-documentsjsonl-streamjson)
   - 4.2 [Hash-Linked Record (`chain.jsonl`) & `control` Cursor](#42-hash-linked-record-chainjsonl--control-cursor)
   - 4.3 [Canonical Tensor & State Digests (`_digest`, `state_digest`)](#43-canonical-tensor--state-digests-_digest-state_digest)
5. [End-to-End System Workflows](#5-end-to-end-system-workflows)
   - 5.1 [Deterministic Training & Boundary Stamping](#51-deterministic-training--boundary-stamping)
   - 5.2 [Independent Segment Verification (`verify_segment.sh` / `ovl.py verify`)](#52-independent-segment-verification-verify_segmentsh--ovlpy-verify)
   - 5.3 [Document Exclusion Forking (`cmd_fork`) & LOO Evaluation](#53-document-exclusion-forking-cmd_fork--loo-evaluation)
6. [Training Verification Deep Dive](#6-training-verification-deep-dive)
   - 6.1 [Two-Tier Verification Model (CPU Consistency vs. GPU Bit-Replay)](#61-two-tier-verification-model-cpu-consistency-vs-gpu-bit-replay)
   - 6.2 [Segment Replay & Fork Verification (`verify_segment`)](#62-segment-replay--fork-verification-verify_segment)
   - 6.3 [Probabilistic Coverage & Performance Benchmarks](#63-probabilistic-coverage--performance-benchmarks)
7. [Security & Cryptographic Trust Model](#7-security--cryptographic-trust-model)
8. [Deployment, Pod Orchestration & Model Export](#8-deployment-pod-orchestration--model-export)
9. [Architectural Limitations & Future Improvements](#9-architectural-limitations--future-improvements)

---

## 1. Executive Summary & Core Principles

When a language model is published, users normally have to trust the publisher's claims about what data was used and how it was trained. **OpenVerifiableLLM** makes the training run itself the evidence: it trains a 23.1M-parameter GPT-2-style model (`TinyGPT`) on one exact pass over English Wikipedia plus 3 conversation epochs, saving full checkpoints at 38 boundaries (37 segments) so that anyone with the same GPU architecture (RTX 5090, CUDA 12.8, PyTorch 2.8.0) can independently recompute any segment and get the exact same bits.

```mermaid
graph LR
    Data["Prepared Stream<br/>(tokens.u16, mask.u8, documents.jsonl)"] -->|"Sequential memmap"| Trainer["Trainer (RTX 5090)<br/>simple/ovl.py"]
    Trainer -->|"Every 18,080 steps"| Artifacts["Run Artifacts<br/>ckpt-XXXXX.pt + chain.jsonl"]
    Artifacts -->|"Async RFC 3161 DER"| TSA["FreeTSA & DigiCert<br/>(anchor / .tsr)"]
    Artifacts -->|"Published to HF / GitHub"| Verifier["Independent Verifier (RTX 5090)<br/>ovl.py verify --segment k"]
    Data --> Verifier
    Verifier -->|"Recompute k -> k+1"| Match["Bit-for-Bit MATCH / MISMATCH"]
```

### Architectural Principles

1. **Segmented Reproducibility Over Full Replay:** Replaying an entire multi-day run is too expensive for independent checkers. Splitting training into 37 checkpoint-bounded ~20-minute segments lets many verifiers check random slices in parallel.
2. **Complete State Commitments:** Each boundary in `chain.jsonl` hashes not just model weights (`model_digest`), but the full model + AdamW optimizer state (`state_digest`), the exact data cursor (`control`), a running hash of every input batch (`batches`), and the previous chain entry (`previous`).
3. **CPU Consistency vs. GPU Bit-Replay:** Anyone on a laptop CPU can verify the hash chain, file integrity, and RFC 3161 timestamps in ~2 minutes (`simple/check_release.sh`). Recomputing actual training steps bit for bit requires the target GPU architecture (`RTX 5090`).
4. **Provable Data Exclusion via Forking:** A run can be forked at any boundary $K$ (`cmd_fork`) to exclude specific Wikipedia articles from that point onward, sharing the exact cryptographic prefix $0..K$ with the original run.

---

## 2. High-Level System Architecture

```mermaid
flowchart TD
    subgraph Prep ["Data Preparation (Deterministic CPU Rebuild)"]
        Wiki["Raw Wikipedia Dump"] --> Rebuild["simple/rebuild_prep.sh"]
        Rebuild --> StreamFiles["tokens.u16 + mask.u8 + documents.jsonl + stream.json"]
    end

    subgraph Core ["Core Engine (simple/)"]
        OVL["ovl.py (train, verify, fork, chat, bench)"]
        Model["model.py (TinyGPT, attn_impl='manual')"]
        Data["data.py (_collate, stream_arrays, configure)"]
        Stamp["stamp.py (RFC 3161 FreeTSA & DigiCert)"]
        OVL --> Model
        OVL --> Data
        OVL --> Stamp
    end

    subgraph Audit ["Verification, Proofs & Export"]
        Proof["proof.py (Per-article segment/exclusion proof)"]
        LOO["loo_eval.py (Original vs. Fork LOO evaluation)"]
        Export["export_gguf.py / export_safetensors.py"]
        Spec["spec/ (Lean 4: Chain.lean, Odds.lean, Exclusion.lean)"]
    end

    subgraph Presentation ["Static Evidence Site (frontend/)"]
        Snapshot["public/data/evidence.json"]
        Validator["src/data/validate.ts"]
        UI["React SPA (Results, Timeline, CheckLadder)"]
        Snapshot --> Validator --> UI
    end

    StreamFiles --> OVL
    OVL --> Proof
    OVL --> LOO
    OVL --> Export
```

---

## 3. Core Subsystems & Component Breakdown

### 3.1 Verifiable Training & Replay Engine (`simple/ovl.py`)
`simple/ovl.py` is the single-file core of the project. It implements five subcommands:
- **`train`**: Initializes a seeded model (or resumes from the latest validated `chain.jsonl` boundary), enforces recipe and data-commitment checks (`check_recipe_and_data`), and runs `run_phases()` across `("wikipedia", 0)` and `("conversation", 0..2)`.
- **`verify`**: Supports CPU-only release verification (`--weights`), anchor/timestamp validation (`check_anchor`), or GPU segment replay (`--segment K`, `--random N`, `--all`).
- **`fork`**: Copies entries `0..K` from a source run, writes a `fork` entry at `K+1` with identical model/optimizer state and explicit `exclude` target ranges, and prepares the fork directory for continued training.
- **`chat`** & **`bench`**: Interactive inference and deterministic step-time benchmarking.

### 3.2 Model Architecture & Determinism Controls (`simple/model.py`)
`simple/model.py` defines `TinyGPT` (alongside three experimental op-family baselines: `MLPLanguageModel`, `LSTMLanguageModel`, `TinyCNN` used in hardware nondeterminism studies):
- **Configuration (`RECIPE`):** 6 layers (`num_layers=6`), 6 heads (`num_heads=6`), 384 embed dim (`embed_dim=384`), 512 max sequence length (`max_seq_len=512`), 32,000 byte-level BPE vocab (`vocab_size=32000`), `dropout=0`, tied input/output embeddings (`lm_head.weight = transformer.wte.weight`), ~23.1M dense parameters.
- **Forward Pass Design:** Input token IDs look up token + positional embeddings (`wte(idx) + wpe(pos)`), pass through 6 Pre-LayerNorm transformer blocks (`ln_1` → `CausalSelfAttention` → residual, `ln_2` → 4× `Linear` + `GELU` + `Linear` MLP → residual), then `ln_f` → tied `lm_head` logits.
- **Mixed Precision & Optimizer:** Forward pass runs under `torch.autocast(DEV, dtype=torch.bfloat16, cache_enabled=False)`, masked cross-entropy loss is computed in `float32`, and updates use `AdamW(lr=schedule, weight_decay=0.01, betas=(0.9, 0.999), eps=1e-8, foreach=True, fused=False)`. Learning rate is a pure function of `(phase, global_step)` (2,000-step linear warmup + cosine decay `0.0006 → 0.00006` on Wikipedia; flat `0.0001` on conversation).
- **Manual Attention (`attn_impl="manual"`):** Avoids fused `scaled_dot_product_attention` backends in favor of explicit `(q @ k.T) * (1 / sqrt(d))` + causal mask + `F.softmax` + `@ v` so kernel selection remains deterministic.
- **CUDA Determinism (`ovl.py:deterministic()`):** Sets `CUBLAS_WORKSPACE_CONFIG=:4096:8`, disables `allow_tf32` on matmul and cuDNN, disables `bf16`/`fp16` reduced-precision reductions, sets `cudnn.benchmark = False`, `cudnn.deterministic = True`, and `torch.use_deterministic_algorithms(True)`.
- **Container CPU Quota Awareness (`cpu_threads()`):** Reads `/sys/fs/cgroup/cpu.max` and caps the prefetch pool to `min(quota_cores, 4)` so rented GPU pods do not get throttled by host-wide `os.cpu_count()` oversubscription.

### 3.3 Prepared Data Stream & Seeding (`simple/data.py`)
`simple/data.py` is copied unchanged from the data-preparation commit (`3f882ad`) to guarantee identical token IDs (`PAD, BOS, EOS, USER, ASSISTANT, OFFSET = range(6)`), `_collate()` batch padding, `np.memmap` stream readers, and single-threaded CPU `configure(seed)` initialization.

### 3.4 RFC 3161 Timestamp Anchoring (`simple/stamp.py`)
While training runs, `stamp_async()` spawns a daemon thread at each boundary to compute `entry_hash(entry)` and send DER-encoded `TimeStampReq` queries to **FreeTSA** (`https://freetsa.org/tsr`) and **DigiCert** (`http://timestamp.digicert.com`), storing `.tsr` replies under `RUN/timestamps/`. `stamp.py --check` verifies signatures using `openssl` (with `OVL_OPENSSL` allowing macOS users to point to Homebrew `openssl@3` instead of system LibreSSL).

### 3.5 Per-Article Membership Proofs & LOO Fork Evaluation (`simple/proof.py`, `simple/loo_eval.py`)
- **`proof.py`**: Given a Wikipedia `page_id`, verifies `chain.jsonl` against `anchor.json` and `stream.json`, locates the article's `[target_start, targets]` interval in `documents.jsonl`, and outputs a JSON proof identifying either the exact training segments or the fork exclusion range.
- **`loo_eval.py`**: Compares an original run against a document-exclusion fork. Before computing any loss, it verifies both chains, hashes `documents.jsonl`, `tokens.u16`, and `mask.u8` against `stream.json`, proves the fork shares the exact prefix of the original chain, and reports `base_weight_relative_distance` (skipping tied `lm_head.weight` so embeddings are counted once).

### 3.6 Lean 4 Formal Specification (`spec/`)
A zero-dependency Lean 4.35.0 project proving mathematical properties of models that mirror `ovl.py`:
- `OVL/Chain.lean`: `anchor_binds_chain` — two valid chains matching the same anchor are identical unless there is a SHA-256 collision.
- `OVL/Odds.lean`: `count_miss`, `odds_95`, `odds_99` — $M$ independent random checks over $N=37$ segments miss a corrupted segment with probability $((N-1)/N)^M$ (110 checks for 95%, 169 for 99%).
- `OVL/Exclusion.lean`: `le_nextTarget`, `skipped_excluded`, `nextTarget_not_excluded` — proves `next_target` skips all and only excluded target ranges.

### 3.7 Static Evidence Frontend (`frontend/`)
A React + TypeScript offline-capable SPA presenting a pinned snapshot (`public/data/evidence.json` from Hugging Face revision `96dc282a` and release `v1.1.0`). Before rendering, `src/data/validate.ts` recomputes every chain entry hash, link, and anchor match in the browser (catching accidental corruption, though not cryptographic signatures).

---

## 4. Data Architecture & Schema Specifications

### 4.1 Prepared Stream Layout (`tokens.u16`, `mask.u8`, `documents.jsonl`, `stream.json`)
- **`tokens.u16`**: Little-endian `uint16` memory-mapped flat array of all token IDs.
- **`mask.u8`**: `uint8` memory-mapped array marking loss-eligible target tokens (`1`) vs. context/padding (`0`).
- **`documents.jsonl`**: One JSON object per document with `identity: [source_sha256, page_id, revision_id]`, `offset`, `tokens`, `target_start`, and `targets`.
- **`stream.json`**: Metadata table containing total `targets` and SHA-256 hashes of `documents.jsonl`, `tokens.u16`, and `mask.u8`. Entry 0 of `chain.jsonl` commits to the SHA-256 of `stream.json` for both `wikipedia` and `conversation`.

### 4.2 Hash-Linked Record (`chain.jsonl`) & `control` Cursor
Each line in `chain.jsonl` is serialized with `json.dumps(entry, sort_keys=True)`:

```json
{
  "index": 1,
  "kind": "progress",
  "control": {
    "phase": "wikipedia",
    "epoch": 0,
    "global_step": 18080,
    "phase_step": 18080,
    "cursor": 296222720,
    "pos": [12345678, 512],
    "batches": "<sha256-of-all-prior-input-batches>",
    "exclude": {"wikipedia": [[1000, 250]]}
  },
  "state": "<sha256-of-model-and-optimizer-tensors>",
  "model": "<sha256-of-sorted-model-state-dict>",
  "previous": "<sha256-of-canonical-entry-0>",
  "time": 1760971123.45
}
```
Entry `0` (`kind: "initial"`) additionally records `environment` (`torch`, `cuda`, `cudnn`, `gpu`, `cublas_workspace`), `recipe` (`recipe_digest()`), and `data` (`stream.json` hashes). Valid `kind` values are `initial`, `progress`, `base`, `transition`, `epoch`, `fork`, and `final`.

### 4.3 Canonical Tensor & State Digests (`_digest`, `state_digest`)
To avoid pickle/zip metadata nondeterminism, `ovl.py` hashes raw tensor bytes deterministically on CPU:
- Formats `f"{name}|{t.dtype}|{t.numel()}|"` followed by `t.detach().reshape(-1).contiguous().cpu().view(torch.uint8).numpy().tobytes()`.
- `model_digest()` sorts `model.state_dict().items()` by key.
- `state_digest()` hashes all `model.*` tensors followed by all `opt.state` entries (`opt.{i}.{k}`) in parameter order.

---

## 5. End-to-End System Workflows

### 5.1 Deterministic Training & Boundary Stamping
```mermaid
sequenceDiagram
    autonumber
    participant Stream as Memmap Stream (data.py)
    participant Prefetch as CPU Prefetch Thread
    participant GPU as Deterministic CUDA (ovl.py)
    participant Disk as Run Directory
    participant TSA as FreeTSA / DigiCert

    Stream->>Prefetch: Seek to ctl["pos"], skip excluded target_start
    Prefetch->>GPU: Collate batch (B=32, T=512)
    GPU->>GPU: step(): verify contiguous target_ids, bfloat16 autocast, AdamW
    Note over GPU: Repeat 18,080 updates per segment
    GPU->>Disk: Atomic write ckpt-XXXXX.pt (control, model, opt)
    GPU->>Disk: Append + fsync entry to chain.jsonl
    GPU--)TSA: stamp_async() DER TimeStampReq -> entry-XXXXX.{tsa}.tsr
```

### 5.2 Independent Segment Verification (`verify_segment.sh` / `ovl.py verify`)
```mermaid
sequenceDiagram
    autonumber
    participant Checker as Checker Pod (RTX 5090)
    participant HF as Hugging Face Dataset
    participant Verifier as ovl.py verify

    Checker->>HF: Fetch chain.jsonl, anchor.json, *.tsr, stream files
    Checker->>Verifier: Pick random segment k (or SEGMENTS="7 8")
    Checker->>HF: Fetch only ckpt-k.pt (and ckpt-(k+1).pt if fork)
    Verifier->>Verifier: Verify chain links, anchor.json, and OpenSSL timestamps
    Verifier->>Verifier: Load ckpt-k.pt, replay run_phases() to boundary k+1
    Verifier-->>Checker: Compare state_digest & model_digest -> MATCH / MISMATCH
```

### 5.3 Document Exclusion Forking (`cmd_fork`) & LOO Evaluation
1. `ovl.py fork --run SRC --out FORK --at K --exclude-articles ...` validates `K`, copies `chain.jsonl[0..K]` and `ckpt-K.pt` unchanged, and writes entry `K+1` (`kind: "fork"`) with the same `state`/`model` hashes and `control["exclude"]["wikipedia"]` ranges.
2. `ovl.py train --data PREP --out FORK` resumes from `K+1`, skipping excluded documents via `next_target()` while `step()` enforces that all remaining `target_ids` remain strictly contiguous.
3. `loo_eval.py` cryptographically proves shared ancestry up to `K`, verifies both final models, and measures loss on removed vs. control articles.

---

## 6. Training Verification Deep Dive

### 6.1 Two-Tier Verification Model (CPU Consistency vs. GPU Bit-Replay)

| Tier | Command | Hardware | What It Proves |
| :--- | :--- | :--- | :--- |
| **Consistency Check** | `bash simple/check_release.sh` / `ovl.py verify --weights` | Any CPU (~2 min) | `chain.jsonl` links are unbroken, `anchor.json` matches the chain head and release hashes, DigiCert & FreeTSA `.tsr` timestamps are valid, and released `.pt`/`.safetensors` weights match the `base`/`final` entry's `model_digest`. Recomputes no training. |
| **Segment Verification** | `bash simple/verify_segment.sh` / `ovl.py verify --segment K` | RTX 5090 (~20 min/segment) | Loads `ckpt-K.pt`, replays all 18,080 updates to boundary `K+1`, and proves bit-for-bit `MATCH` on `kind`, `control`, `state_digest`, and `model_digest`. |

### 6.2 Segment Replay & Fork Verification (`verify_segment`)
For any segment $k \to k+1$:
1. **Standard Segments:** `verify_segment()` initializes `fresh()`, loads `ckpt-k.pt` (`control`, `model`, `opt`), invokes `run_phases()` from `chain[k]["control"]`, and returns `STOP` at the first `on_boundary` callback. It asserts exact equality on `kind`, `control` (including `pos`, `cursor`, and `batches` hash), `state_digest(model, opt)`, and `model_digest(model)`.
2. **Fork Entries (`want["kind"] == "fork"`):** Verifies that `state` and `model` digests remain identical to `chain[k]`, all non-`exclude` control fields match `chain[k]["control"]`, `chain[k]` was in `"wikipedia"` with no prior `"exclude"`, and every `[start, count]` exclusion range satisfies `start >= cursor` and `count > 0`.
3. **Strict Shape & Anchor Guards:** `verify --weights` rejects tensors whose shape differs from `TinyGPT` (`#506`), `read_chain()` rejects non-integer indices (`#492`), and `verify` requires `anchor.json` + both RFC 3161 timestamps unless `--no-anchor` / `--no-timestamps` is passed for unanchored local runs.

### 6.3 Probabilistic Coverage & Performance Benchmarks
- **Sampling Odds (`spec/OVL/Odds.lean`):** With $N=37$ segments, $M$ independent random checks miss a single tampered segment with probability $((N-1)/N)^M$ (**110 checks → 95% confidence**, **169 checks → 99% confidence**).
- **Measured Throughput (`docs/how-it-works.md`, `simple/bench_sizes.py`):**
  - **23.1M model on RTX 5090:** **63 ms/update** (~19–20 min per 18,080-step segment; ~10 h clean train; ~US\$21 for a clean train + full 37-segment check at \$1.19/hr).
  - **Released Oct 2026 run:** **37 / 37 segments** recomputed bit for bit by the project on a second RTX 5090 (`follow.sh` live shadow pod + post-run checks).

---

## 7. Security & Cryptographic Trust Model

- **Tamper-Evident Chain:** Modifying any weight, optimizer state, hyperparameter, or batch in segment $k$ alters `state` or `batches` in entry $k+1$, breaking every subsequent `previous` link and `anchor.json`.
- **Anti-Backdating:** RFC 3161 `.tsr` tokens from two independent authorities bind `chain.jsonl` entries to wall-clock time.
- **Checkpoint Safety (`simple/review_ckpt.py`):** Before publishing checkpoints, inspects zip members, enforces restricted unpickling, and checks allowed strings/hashes to prevent arbitrary pickle code execution.
- **Atomic Persistence:** Checkpoints and state files are written to temporary files and atomically swapped (`_atomic_torch_save`, `_atomic_write_text`), with checkpoints always written before `chain.jsonl` appends so crashes never leave a committed entry without its checkpoint.

---

## 8. Deployment, Pod Orchestration & Model Export

- **Production Training (`simple/run_full.sh`):** Runs `bench`, `train` (resuming safely from the last validated `chain.jsonl` entry unless `final` is committed), spot-checks segments, and runs a chat sample.
- **Live Shadow Verification (`simple/follow.sh`):** Runs on a second GPU pod during training to mirror checkpoints and verify each segment as soon as its boundary closes.
- **One-Click Community Verification (`simple/checker_pod.sh`, `simple/verify_segment.sh`):** Installs hash-pinned `requirements/pod.lock`, downloads only the needed checkpoints via parallel ranged requests (`simple/fetch.sh`), and prints a single `MATCH`/`MISMATCH` summary line.
- **CPU Laptop Check (`simple/check_release.sh`):** Sets up a CPU venv, checks release file hashes (`check_release_hashes.py`), verifies `chain.jsonl`, `anchor.json`, `.tsr` timestamps, and released `.pt` weights.
- **Model Exports (`export_gguf.py`, `export_safetensors.py`, `Modelfile`):** Converts released `.pt` weights to Safetensors (bit-exact, accepted by `verify --weights`) or F32 GGUF for `llama.cpp` / Ollama (`ollama run ryoari/openverifiablellm`).

---

## 9. Architectural Limitations & Future Improvements

1. **Synchronous Boundary Checkpointing (GPU Idle Time):** `boundary()` currently runs `state_digest()` CPU tensor copies, `_atomic_torch_save()`, and `chain.jsonl` `fsync` synchronously on the main thread, leaving the GPU idle at every 18,080-step boundary.
   - *Improvement:* Snapshot tensors to pinned CPU RAM and offload hashing, `.pt` serialization, and ordered `chain.jsonl` appends to a single-slot background writer thread (preserving checkpoint-before-chain crash safety).
2. **Unpinned Host Prefetch Transfers:** `step()` uses `non_blocking=True` for host-to-device copies, which only overlaps asynchronously when host tensors are pinned; adding `pin_memory()` in `prefetch()` improves CPU→GPU overlap without altering any computed bit.
3. **Full 22 GB Data Download per Segment Check:** `verify_segment.sh` currently fetches the full prepared stream to verify one segment; publishing per-segment data slices (`docs/roadmap.md`) cuts checker bandwidth and cost significantly.
4. **Self-Reported Check Results:** Community check outputs are currently self-reported; signing check results and selecting segments via a public randomness beacon (e.g., `drand`) prevents fake or cherry-picked reports.
5. **Tokenizer Not Committed in `chain.jsonl` / `stream.json`:** `tokenizer.json` is not currently hashed in `stream.json` or entry `0`. Future improvements include: (a) hashing `tokenizer.json` in `stream.json` and entry `0`, (b) deterministic/committed BPE tokenizer training, and (c) round-trip text-to-token verification in `proof.py` / `loo_eval.py`.
6. **Near-Duplicates in Exclusion Forks:** Document-level exclusion (`cmd_fork`) leaves other articles mentioning the excluded subject in the corpus; topic-level exclusion filters (with filter code/version committed in `chain.jsonl`) are planned to close this gap.
7. **Single-GPU-Type Determinism Lock-In & Scale:** Bit-exact replay currently holds only on `RTX 5090` (CUDA 12.8, PyTorch 2.8.0) and single-GPU runs. Cross-architecture verification (via fixed-point/defined-rounding paths) and deterministic multi-GPU collectives remain open research areas.
8. **Linear Article Lookup & Windows File Locking:** `proof.py:find_article()` scans `documents.jsonl` linearly (solvable with a `page_id → byte_offset` index), and native Windows lacks `fcntl` locking (`fcntl = None` in `ovl.py`).
