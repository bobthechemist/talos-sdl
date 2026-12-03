# Shutdown Delay: Disabling the Reflective Log

**Status:** Deferred — the current branch is not allowed to modify the files listed below. This document is the implementation plan for when the branch restriction is lifted.

## Problem

`/quit` is slow. `/quit` itself only sets `is_running = False` (`host/cogs/core_cog.py:25`); all of the cost is in the `finally` block of `ChatApp.run()` → `ChatApp._shutdown()` (`host/ai/chat.py:154`):

1. `dln.finalize()` → `update_reflective_log()` (`dln/dln.py:188`) re-embeds **every** eligible `ScienceLog` row for the session, one document at a time, through Chroma's `DefaultEmbeddingFunction` (ONNX `all-MiniLM-L6-v2`, CPU, lazily loaded on first call). A single session can be 50–100+ documents → 50–100 separate ONNX inferences plus 50–100 write transactions against `.talos/chroma_db/chroma.sqlite3`.
2. Chroma's `PersistentClient` `System` is torn down at process exit; `LocalSegmentManager.stop()` closes/persists the HNSW index for every collection touched — `.talos/chroma_db` currently holds **60+ collections**.
3. `device_manager.stop()` → `disconnect_all()` does `thread.join(timeout=2)` per device (`host/core/device_manager.py:147`); listener threads are parked in `readline()` with a 0.1 s serial timeout plus a 0.05 s poll. Minor, but nonzero with several instruments.
4. Amplifier: the workspace (including `.talos/`) lives under OneDrive, so SQLite writes and many small file writes are hit by change-tracking and Defender scanning.

## Key finding

**The reflective log is written but never read.** `query_vector()` (`dln/dln.py:304`) and `query_vector_all_sessions()` (`dln/dln.py:347`) have no callers anywhere. `DataCog.handle_data` (`host/cogs/data_cog.py:17`) uses a plain relational query, and the RAG helpers `_extract_entities` (`data_cog.py:53`) and `_synthesize_context` (`data_cog.py:59`) are never called. `update_reflective_log()` is invoked only from `finalize()`.

So the fix is a **kill switch**, not a removal: keep all the vector logic intact so RAG can be turned on later.

---

## Implementation

### 1. `dln/dln.py` — add the flag and make the store lazy

In `DigitalLabNotebook.__init__` (around line 22–36), replace the eager `VectorStoreManager` construction:

```python
def __init__(self, db_path: str, enable_reflective_log: bool = True):
    ...
    self.enable_reflective_log = enable_reflective_log
    self._vector_store = None
    if enable_reflective_log:
        self._vector_store = _vector_store.VectorStoreManager(db_path)

@property
def vector_store(self):
    if self._vector_store is None:
        raise RuntimeError("Reflective log is disabled (enable_reflective_log=False).")
    return self._vector_store
```

Lazy instantiation is what actually removes the exit cost: if the client is never created, there is no `System` to tear down at process exit.

### 2. `dln/dln.py` — gate the write in `finalize()`

Around line 188:

```python
self.log_science(entry_type='summary', data={'text': summary_text})
if self.enable_reflective_log:
    self.update_reflective_log()
```

### 3. `dln/dln.py` — guard the read paths

Add an early `return []` at the top of `query_vector()` (line 304) and `query_vector_all_sessions()` (line 347):

```python
if not self.enable_reflective_log:
    return []
```

`query_vector` already returns `[]` when `collection.count() == 0`, but the guard is required because `get_or_create_collection()` would still touch the client.

### 4. `host/ai/chat.py` — wire the flag from config

Line 28:

```python
dln_config = world_model.get("dln_config", {})
self.dln = DigitalLabNotebook(
    db_path=".talos/lab_notebook.db",
    enable_reflective_log=dln_config.get("enable_reflective_log", True)
)
```

### 5. `world_model.json` — the setting itself

```json
"dln_config": { "enable_reflective_log": false }
```

Mirror the same key in `world_model.json.template` so new configs inherit it.

---

## Optional / secondary

- **Batch the upserts.** `VectorStoreManager.add_entry()` (`dln/_vector_store.py:27`) is called once per row. Collect documents/ids/metadatas into lists and issue a single `collection.upsert()` — matters if RAG is ever re-enabled.
- **Incremental indexing.** Track the max indexed `log.id` (or diff with Chroma `get`) so `update_reflective_log()` does not re-embed entries already indexed during the run.
- **Move `import chromadb` inside `__init__`** in `dln/_vector_store.py` to cut startup cost when the feature is off.
- **`ANONYMIZED_TELEMETRY=False`** — Chroma's Posthog telemetry client can add a network stall at exit on some versions.
- **Move `.talos/` out of the OneDrive-synced path** (or add an exclusion).
- **Lower `join(timeout=2)`** in `DeviceManager.disconnect_device()` (`host/core/device_manager.py:147`) to ~0.3 s, since the listener loop polls every 50 ms.
- **Pre-load the embedding model at startup** if RAG is re-enabled, so the first upsert does not pay the model-load cost at exit.

---

## Files affected

| File | Change | Required |
|---|---|---|
| `dln/dln.py` | flag param, lazy `vector_store` property, gate `finalize()`, guard both vector query methods | Yes |
| `host/ai/chat.py` | read `dln_config`, pass flag at line 28 | Yes |
| `world_model.json` | add `dln_config.enable_reflective_log` | Yes |
| `world_model.json.template` | mirror the key | Recommended |
| `host/summarize.py` | pass the flag at line 45 for consistency | Optional (never touches the vector store) |
| `dln/_vector_store.py` | lazy import, batched upsert | Optional |

**No changes needed:** `dln/verification.py` (the integrity hash is computed only from SQLite tables, so `check_integrity()` stays valid for old and new sessions), `dln/__init__.py`, `host/cogs/data_cog.py`, `tests/dln/test_tampering.py`, `requirements.txt` (keep `chromadb` + `onnxruntime` for future re-enable), `docs/api/dln.md` (auto-generated from docstrings).

## Side effects to note

- `update_reflective_log()` appends a `system` log entry (`dln/dln.py:283`). Skipping it means that entry no longer appears in finalized sessions — check whether any report template expects it.
- Existing collections in `.talos/chroma_db/` are not deleted; re-enabling the flag still allows semantic queries over historical sessions.
- New sessions created while the flag is off will have empty collections, so historical RAG will be incomplete for that gap.

## Verification when implemented

Time the stages rather than guessing:

```python
import time
t0 = time.time()
if self.dln.current_session_id is not None:
    self.dln.finalize(summary_text="User exited Cockpit.")
print(f"finalize: {time.time()-t0:.2f}s")
t1 = time.time()
self.device_manager.stop()
print(f"device stop: {time.time()-t1:.2f}s")
print(f"total incl. process exit: {time.time()-t0:.2f}s")
```

Expected result with the flag off: `finalize` drops to a single SQLite insert plus the hash scan, and process exit has no Chroma teardown.
