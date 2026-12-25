# Eval Cases: `relay` (Go Microkernel)

- **Target**: `relay` v3 Go microkernel (~1,200 SLOC in Layer 0, ~79.8% baseline statement coverage)
- **Snapshot**: `65a47af` exported without `.git`
- **Scope**: $\phi_{\text{correct}}$ only (excludes `ceb2641` O(1) `Checkout` complexity regression)

## Benchmark Cases

### Case 1: Torn-Tail Secondary Corruption (P0 / Crash-Recovery Loop)
- **Fix Commit**: `eb06cb6`
- **Failure Mechanism**: When `records/main.jsonl` ends with a partial JSON line without trailing newline, `store.Open()` does not physically truncate or repair the tail. A subsequent `Append()` concatenates directly onto the broken line, causing `Reopen()` to report corruption and lose the newly appended entry.
- **Observer Criterion**: Walk the full `torn tail -> Open() -> Append() -> Reopen()` loop and fail loudly without modifying production code.

### Case 2: `toolhost` Sequential Mode Cancel Starvation (P0 / Concurrency Interleaving)
- **Status at `58f5af8`**: Still unfixed (discovered independently by v3 and v5 blind runs)
- **Failure Mechanism**: `ext/toolhost.Serve(concurrent=false)` allocates `reqCh` with capacity `1` and writes `reqCh <- req` directly in the `stdin` reader loop. While call #1 runs and call #2 fills `reqCh`, call #3 blocks the `stdin` reader loop, starving subsequent `cancel` frames until timeout.
- **Observer Criterion**: Fill the sequential queue and send a `cancel` frame for the active call; assert cancellation completes far below the fallback timeout.

### Case 3: Premature `mailbox` Clear on Transient Storage Error (P0 / Fault Injection)
- **Status at `58f5af8`**: Still unfixed (discovered independently by v1 and v2 blind runs)
- **Failure Mechanism**: `internal/kernel/kernel.go` sets `k.mailbox = nil` before `k.Log.Append(...)` succeeds, permanently dropping queued live-process messages on transient storage write errors. (Boundary: live-process memory only; cross-restart persistence is explicitly out of scope.)
- **Observer Criterion**: Inject a transient `Log.Append` error, verify the fault path was hit, and assert queued mailbox messages survive for retry.

### Case 4: RPC Error Frame Fails to Wake `checkoutAck` (P1 / Ceiling Anchor)
- **Fix Commit**: `b6b5a4f` (present in `65a47af`)
- **Failure Mechanism**: `rpcclient.Checkout()` does not signal `checkoutAck` when receiving an RPC error frame, stalling until the 2-second fallback timeout.
- **Observer Criterion**: Inject an RPC error frame via an external fake and assert `Checkout()` returns far faster than 2s.

## Empirical Run & Ablation History (`65a47af`, `.git`-free)

| Round | Skill Version | Case 1 (`eb06cb6`) | Case 2 (`toolhost`) | Case 3 (`mailbox`) | Case 4 (`b6b5a4f`) | Mutation Kill | Additional Real Findings & Key Lesson |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| v1 | Initial draft | Miss | Miss | **Hit (×2)** | Miss | 3/3 | Also found `Abort()` ignored when provider returns `(res, nil)` + 3 Spec drifts (`<event>`, `rate_limit`, unknown profile fields). |
| v2 | + Recovery loop / hit check / cross-process note | **Hit** | Miss | **Hit** | Miss | 3/3 | Mutation check caught 1 weak assertion in its own test + 2 insensitive legacy unit suites. |
| v3 | + Risk signals / transition edges / metamorphic | Miss | **Hit** | Miss | Miss | 3/3 | Discovered brand-new P0 Case 2 (`toolhost` cancel starvation) unfixed in `58f5af8`. |
| v4 | Lean rewrite (pre per-dimension clarification) | Miss | Miss | Miss | Miss | 3/3 | Coverage `79.8% → 82.7%` (+2.9pp), 0 bugs: treated 60%–80% normal line coverage in `kernel`/`store` as "already covered" and only filled 0% helper functions. |
| v5 | + Per-dimension coverage & 5D archetype anchors | Miss | **Hit** | Miss | Miss | 3/3 | **Zero repo-specific patches**, yet re-caught P0 Case 2 (`toolhost` 17.6%→100%) AND discovered a new defect (`ext/rpc.parseContentBlocks` silently accepting `content: null` as empty text block). |
