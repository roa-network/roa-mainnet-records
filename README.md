# roa-mainnet-records

Factual records of on-chain actions taken by the ROA subnet owner on the Bittensor mainnet (finney). Each record states the exact call, its call hash, the signer, and the block where it was executed, so that anyone can check it against public chain data.

This repository holds records only. It holds no code and no credentials.

## What is in a record

One owner call = one record. Each record has three files in `records/`:

- `NNNN-<slug>.md` - the record in plain English with all values in tables.
- `NNNN-<slug>.json` - the same values in machine-readable form (see RECORD-FORMAT.md section 6).
- `NNNN-<slug>.json.sig` - a signature over the exact bytes of the `.json` file, made with the records-only key (see RECORD-FORMAT.md section 4, Signatures).

`NNNN` is a 4-digit sequence starting at `0001`. Numbers are never reused or renumbered. The field list is in RECORD-FORMAT.md.

## Normal order for an owner call

1. The record is published here first, with the exact call and its call hash.
2. A waiting period runs (stated in the record).
3. The owner gives a final go for that one call hash.
4. The call is sent, and the record is updated with the executed block, extrinsic and result.

If a record departs from this order (for example, a one-time owner exception or an urgent safety stop), the record says so in a notice at the top and in its `kind` and `Announcement and wait` fields.

## Category decisions (Council-signed)

This repository also carries Council-signed category decisions in `categories/` (for example `ROA-CATEGORIES/1` for netuid 57). They are not owner calls: they are the signed record of which job categories are open on the subnet and which checklist hashes each category rests on. The proof files named in each decision are published beside it.

## Owner addresses

| Role | Address |
|---|---|
| Subnet owner coldkey | 5Gjff3UBSJQLeCNTdme1Cb5E7SiePiw6QHFsZhJz8JScpkoi |
| Subnet owner hotkey (subnet 57) | 5Dy68uqWebBbN6cKPUFAJk3CNzWcMXYUYcw4i5dLCavoZGbv |
| Records-only signing key | 5Fn9EwUMhQqzXcz2ncwSYDFsDxv7ZfGHU9ThckgHhHPBasRF |

The records-only key is used for nothing else: it holds no funds and has no role on chain.

## How to verify a record from public chain data

You need a finney archive node (your own, or a public one such as `wss://archive.chain.opentensor.ai:443`). All steps are read-only and send nothing.

1. **Network.** The block 0 hash of your node must equal the record's `genesis_hash`.
2. **Call bytes.** Take `call_data_hex`. Byte 0 must equal the pallet index and byte 1 the call index in the runtime metadata of the record's `runtime_spec_version`; the remaining bytes must equal the arguments encoded by hand with their metadata types (the record prints them as `call_parts`).
3. **Call hash.** Compute BLAKE2b-256 of the call bytes. It must equal `call_hash`.
4. **Executed extrinsic.** Fetch the block by `block_hash`; its number must equal `block_number`. The extrinsic at `extrinsic_index` must carry the same call bytes, its hash must equal `extrinsic_hash`, and its signer must equal `origin`.
5. **Events.** The events of that extrinsic must match the record's `events` list, in order, including `result`.
6. **Finality.** `block_number` must be at or below the finalized head of your node.
7. **Read-back.** Re-run each storage read in `readback` and in the check tables at the block hash given; values must match.
8. **Source.** `source_refs` link to the tagged subtensor source for the call and its checks; the line numbers apply to that tag only.
9. **Signature.** Check the `.json.sig` file against the exact `.json` bytes and the records-only key above (RECORD-FORMAT.md section 4). Also check that the commit that added the record matches the order stated in the record.

A short example for steps 2 and 3, with record 0001 values (`0x075c3900` = pallet index `0x07`, call index `0x5c`, netuid 57 as u16 little-endian `0x3900`):

```python
import hashlib
call = bytes.fromhex("075c3900")
print("0x" + hashlib.blake2b(call, digest_size=32).hexdigest())
# must equal the record's call_hash
```

## Corrections

Call, call hash and executed-block values are never edited once filled. A mistake is fixed by a line in the record's `Corrections` section (time, what, why, commit), not by rewriting history.

## Licence

CC0 1.0 Universal. The records are dedicated to the public domain: https://creativecommons.org/publicdomain/zero/1.0/

## Notice

These records describe chain facts only.

Not investment advice, an offer, or a promise of value.
