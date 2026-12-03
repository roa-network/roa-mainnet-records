# RECORD-FORMAT

This file lists the fields of a record, in the order and with the names used in record 0001. Every value is either read (from the chain, from the tagged source, or from the owner's message) and the record says where it was read, or the field says why it is not applicable. Nothing is guessed.

## 1. File naming

- `records/NNNN-<slug>.md` - the record. `NNNN` = 4-digit sequence from `0001`, never reused. `<slug>` = lowercase words joined by `-`, starting with the subnet for per-subnet calls (e.g. `0001-sn57-start-call`).
- `records/NNNN-<slug>.json` - the machine-readable file (section 6).
- `records/NNNN-<slug>.json.sig` - signature over the exact `.json` bytes (section 4).
- One call = one record. A batch call is one record; its inner calls are listed in order.

## 2. Record layout (sections in this order)

1. Title line: `# Record NNNN - <short description>`.
2. Optional **Notice** paragraph, required when the record departs from the normal order.
3. **Where the facts come from** paragraph: the archive node used and the finalized head (number and hash) at the time of reading.
4. `## Header` table (columns: Field | Value | Source).
5. `## Reason` paragraph.
6. `## Effect` list: changes on chain; does not change; undo.
7. Optional `## Companion step: <what>` table, for a linked call the record depends on.
8. `## Checks before the call` table (columns: # | Check | Result).
9. `## Announcement and wait` table.
10. `## Owner exact GO` table.
11. `## Executed` table.
12. Optional read-only tables of follow-up reads (record 0001: `## First emission epoch (read-only)`, columns: Block | Read).
13. `## Corrections` (`none` or a list).
14. `## Files of this record` list.
15. Closing line: `Not investment advice, an offer, or a promise of value.` then `END OF FILE`.

## 3. Fields

### 3.1 Header

| Field | Meaning |
|---|---|
| `record` | `NNNN` |
| `kind` | `owner-call` or `urgent-safety-stop`; any exception to the normal order is stated in brackets |
| `status` | `announced`, `waiting`, `go-given`, `executed`, `failed` or `withdrawn` |
| `network` | `finney` |
| `genesis_hash` | block 0 hash |
| `runtime_spec_version` | runtime at the blocks the record reads |
| `sdk` | package and version used to compose the call, or `none used to compose` with how the bytes were obtained |
| `netuid` | subnet number, for per-subnet calls |
| `pallet` | pallet name and pallet index |
| `call` | call name and call index |
| `args` | every argument: name, type, value, in metadata order |
| `call_parts` | `pallet_index` / `call_index` / `args_hex`, for the hand-encoding check |
| `call_data_hex` | SCALE-encoded call bytes |
| `call_hash` | BLAKE2b-256 of `call_data_hex` bytes |
| `origin` | role of the sending account, its address and public key |
| `source_refs` | subtensor release tag, commit, and file:line links for the call and its checks, with the date they were checked |

### 3.2 Reason and Effect

`Reason`: one plain-English paragraph saying why the call is made. `Effect`: what changes on chain, what does not change, and how it can be undone (or that it cannot, with the source lines that show it).

### 3.3 Companion step (optional)

| Field | Meaning |
|---|---|
| `call` | full call with arguments |
| `call_data_hex` | call bytes |
| `call_hash` | BLAKE2b-256 of the call bytes |
| `signer` | signing account role, address and public key |
| `fee payer` | address, actual fee, and pays_fee |
| `effect` | what the call did, with the event that shows it |
| `executed block / extrinsic` | block number and hash, extrinsic index, extrinsic hash, result, finalized |

### 3.4 Checks before the call

Rows of `#` (check id) | `Check` | `Result`. Each result names the storage read, the block and its hash, and the runtime.

### 3.5 Announcement and wait

| Field | Meaning |
|---|---|
| `record_commit` | commit that first published the record (filled in the next commit) |
| `announced_utc` | time of the public announcement |
| `announcement_links` | links to the announcement posts |
| `waiting_period` | length of the wait |
| `earliest_send_utc` | `announced_utc` + `waiting_period` |
| `planned_block` | planned block or block window |

### 3.6 Owner exact GO

| Field | Meaning |
|---|---|
| `go_utc` | time of the owner's go for this one call |
| `go_text` | the go words, verbatim, with the owner's name replaced by `[owner]` |
| `go_matches_call_hash` | `true` only if the go came after the record with this `call_hash` was public |

### 3.7 Executed

| Field | Meaning |
|---|---|
| `block_number` | block that included the extrinsic |
| `block_hash` | its hash |
| `extrinsic_index` | index in the block (reference `block_number-index`) |
| `extrinsic_hash` | hash of the signed extrinsic |
| `signer` | must equal `origin` |
| `result` | `ExtrinsicSuccess`, or `ExtrinsicFailed` with the decoded error |
| `events` | all events of the extrinsic, in order, with their values |
| `finalized` | `true` when the block is at or below the finalized head read |
| `readback` | read(s) proving the change, with the block they were read at |

### 3.8 Follow-up reads (optional)

Rows of `Block` | `Read`: the storage item, its value, and the block hash. In the `.json` file (section 6), each row is split into the four keys `block`, `block_hash`, `read`, and `value` under `follow_up_reads`.

### 3.9 Corrections

`none`, or a list of entries with time, what, why and commit. Filled values are never rewritten.

## 4. Signatures (records-only key)

- **Key:** a dedicated sr25519 records-only key (Substrate SS58 format 42), used for nothing else (no funds, no chain role). Its public SS58 address is published in `README.md`.
- **Signed bytes:** the exact raw bytes of `records/NNNN-<slug>.json` as committed (UTF-8, LF line endings; never re-serialized).
- **Algorithm:** sr25519 (Schnorrkel) over those exact bytes using the standard Substrate signing context (`b"substrate"`), producing a 64-byte signature.
- **Signature file (`records/NNNN-<slug>.json.sig`):** UTF-8 JSON object with four keys in order:

```json
{"signer": "<records-only SS58 address>", "crypto": "sr25519", "signature": "0x<128 hex chars>", "signed_sha256": "<64-char lowercase hex sha256 of the exact .json bytes>"}
```

- **Updates after execution:** if the `.json` is updated after execution, a second signature file `records/NNNN-<slug>.executed.json.sig` is added; the first signature file is never replaced.
- **Key replacement:** a new record announcing the new address, signed by the old key if it is still held.

### How to verify a signature (read-only)

All checks are read-only and need only the public SS58 address from `README.md`, the `.json` file, and the `.json.sig` file. Verification succeeds only if all four checks pass:

1. `sig["crypto"]` equals `"sr25519"`.
2. `sig["signer"]` equals the records-only SS58 address published in `README.md`.
3. The SHA-256 hex digest of the exact `.json` file bytes equals `sig["signed_sha256"]`.
4. `sig["signature"]` is `"0x"` followed by 128 hex characters (64 bytes), and `Keypair(ss58_address=sig["signer"], crypto_type=KeypairType.SR25519).verify(raw_json, sig_bytes)` is `True`. Any `ValueError` or `TypeError` (for example from a malformed SS58 address or a truncated signature) is a verification failure.

Example snippet (checked against `substrate-interface` 1.9.0 and `py-sr25519-bindings` 0.2.4):

```python
import hashlib
import json
from substrateinterface import Keypair, KeypairType

expected_signer = "<records-only SS58 address from README.md>"
raw = open("records/0001-sn57-start-call.json", "rb").read()
sig = json.load(open("records/0001-sn57-start-call.json.sig", "r", encoding="utf-8"))

assert sig["crypto"] == "sr25519"
assert sig["signer"] == expected_signer
assert hashlib.sha256(raw).hexdigest() == sig["signed_sha256"]

sig_hex = sig["signature"]
assert isinstance(sig_hex, str) and sig_hex.startswith("0x") and len(sig_hex) == 130
sig_bytes = bytes.fromhex(sig_hex[2:])
assert len(sig_bytes) == 64

kp = Keypair(ss58_address=sig["signer"], crypto_type=KeypairType.SR25519)
assert kp.verify(raw, sig_bytes) is True
print("SIGNATURE VALID")
```

Pass the `.json` bytes as `bytes` (opened with `"rb"`), not decoded text, so the exact committed bytes are hashed and checked.

## 5. Values that are not applicable

When the normal order was not followed, the field states it in words (for example `none before execution (one-time exception)` or `not applicable`), never an empty cell.

## 6. Machine-readable file (`.json`)

```json
{
  "format": "roa-owner-call/1",
  "record": "NNNN",
  "kind": "owner-call",
  "status": "executed",
  "network": "finney",
  "genesis_hash": "0x...",
  "runtime_spec_version": 0,
  "sdk": "...",
  "netuid": 0,
  "pallet": "...",
  "call": "...",
  "args": [{"name": "...", "type": "...", "value": "..."}],
  "call_parts": {"pallet_index": "0x..", "call_index": "0x..", "args_hex": "0x..."},
  "call_data_hex": "0x...",
  "call_hash": "0x...",
  "origin": "...",
  "source_refs": ["..."],
  "companion": null,
  "checks": [{"id": "...", "check": "...", "result": "..."}],
  "announcement": {"record_commit": null, "announced_utc": null, "announcement_links": [], "waiting_period": "...", "earliest_send_utc": null, "planned_block": null},
  "go": {"go_utc": null, "go_text": null, "go_matches_call_hash": null},
  "executed": {"block_number": null, "block_hash": null, "extrinsic_index": null, "extrinsic_hash": null, "signer": null, "result": null, "events": [], "finalized": null, "readback": null},
  "follow_up_reads": [{"block": null, "block_hash": null, "read": null, "value": null}],
  "corrections": []
}
```

Rules: keys in this order; UTF-8; LF line ends; 2-space indent; `null` for values not yet known; `[]` for `follow_up_reads` when there are none. Nested keys under `announcement`, `go` and `executed` keep their section 3 field names (`go_utc`, `go_text`, `go_matches_call_hash`). The `.md` repeats every value of the `.json` (prose-only sections such as Notice, Reason, Effect and Files live in `.md` only); if they differ, the signed `.json` is the reference and the difference is entered as a correction.

Not investment advice, an offer, or a promise of value.
