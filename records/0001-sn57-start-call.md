# Record 0001 - Subnet 57 start call (burn-only phase)

**Notice - how this record differs from the normal process.** Our rule is that every owner call is published here first, with its exact call and call hash; then a waiting period runs; then the owner gives a final go. For this one call the owner made a one-time exception: the record-first step and the waiting period were waived. The call was signed and executed first, and this record is published afterwards with the executed facts. There was no prior public notice and no waiting period. This is not a precedent; later owner calls follow the normal order.

**Where the facts come from.** Every chain value below was read, read-only, from the public finney archive node wss://archive.chain.opentensor.ai:443 (finalized head when read: block 9639961, hash 0xd6a61fbf06618d5b1726b5c8478657fe8ea4b8877a6f167c8fbdadfc461c6906). Anyone can re-read them from the same or any other finney archive node.

## Header

| Field | Value | Source |
|---|---|---|
| record | 0001 | sequence |
| kind | owner-call (published after execution under a one-time owner exception; see notice) | owner instruction |
| status | executed | chain reads below |
| network | finney | archive node |
| genesis_hash | 0x2f0555cc76fc2840a25a6ea3b9637146806f1f44b090c175ffde2a7e5ab36c03 | block 0 hash |
| runtime_spec_version | 497 | read at the executed blocks below |
| sdk | none used to compose: call bytes are read from the executed extrinsic and the hash recomputed from those bytes | archive node |
| netuid | 57 | decoded call params |
| pallet | SubtensorModule (pallet index 0x07) | call bytes byte 0 |
| call | start_call (call index 0x5c) | call bytes byte 1 |
| args | netuid: NetUid (u16) = 57 | decoded call params |
| call_parts | pallet_index 0x07 / call_index 0x5c / args_hex 0x3900 (57 as u16 little-endian) | hand encoding |
| call_data_hex | 0x075c3900 | executed extrinsic |
| call_hash | 0xa37cb16813a5b06fa6817a3312ee6749647d0d2284e337dc27d894dec92217fc | blake2_256(call_data), recomputed, equal to the signing sheet |
| origin | subnet owner coldkey 5Gjff3UBSJQLeCNTdme1Cb5E7SiePiw6QHFsZhJz8JScpkoi (public key 0xcea818e55383676117a6654529f85392505a470a9871ded61f7e23e684a8d446) | extrinsic signer |
| source_refs | Subtensor release tag v497 (commit 24e1fc7b12ea7ce9d390925dac602ba961997824; spec_version 497 at runtime/src/lib.rs#L283; release https://github.com/RaoFoundation/subtensor/releases/tag/v497, 301 redirect from https://github.com/opentensor/subtensor/releases/tag/v497, checked 2026-12-03): dispatch pallets/subtensor/src/macros/dispatches.rs#L1734-L1739 (https://github.com/RaoFoundation/subtensor/blob/24e1fc7b12ea7ce9d390925dac602ba961997824/pallets/subtensor/src/macros/dispatches.rs#L1734-L1739, call_index 92, start_call -> do_start_call); checks and state writes pallets/subtensor/src/subnets/subnet.rs#L630-L656 (https://github.com/RaoFoundation/subtensor/blob/24e1fc7b12ea7ce9d390925dac602ba961997824/pallets/subtensor/src/subnets/subnet.rs#L630-L656, do_start_call) | official subtensor v497 source |

## Reason

Subnet 57 starts emissions in a burn-only phase. Until the network opens for real work, the miner share of emission is burned through the owner's burn weight row, set before the start. No miner incentive is paid outside the owner's own slot in this phase (`MinerBurned` covers miner incentive emission only, pallets/subtensor/src/lib.rs#L2816-L2820 at tag v497, commit 24e1fc7b12ea7ce9d390925dac602ba961997824; MinerBurned = 1.0 at the first emission epoch).

## Effect

- Changes on chain: the subnet is started; the first-emission marker is set (event SubtensorModule.FirstEmissionBlockNumberSet for subnet 57, value 9637082).
- Does not change: no transfer and no stake move are part of this call; the only balance events are the transaction fee (172344 rao paid by the signer).
- Undo: cannot be undone in runtime 497. In pallets/subtensor/src/subnets/subnet.rs#L633-L636 and #L648-L650 (tag v497, commit 24e1fc7b12ea7ce9d390925dac602ba961997824, checked 2026-12-03), `do_start_call` enforces `ensure!(FirstEmissionBlockNumber::<T>::get(netuid).is_none(), Error::<T>::FirstEmissionBlockNumberAlreadySet);` and writes `FirstEmissionBlockNumber::<T>::insert(netuid, next_block_number);`, `SubtokenEnabled::<T>::insert(netuid, true);`, and `SubnetState::<T>::insert(netuid, SubnetLifecycleState::Started);`. No extrinsic in `pallets/subtensor` or `pallets/admin-utils` clears `FirstEmissionBlockNumber` or moves an existing `Started` subnet back to `Registered`; `init_new_network` (called from `do_register_network`) only writes `SubnetLifecycleState::Registered` for a newly allocated or reused netuid (pallets/subtensor/src/subnets/subnet.rs#L405 and #L548 at tag v497, commit 24e1fc7b12ea7ce9d390925dac602ba961997824). The only removal of `FirstEmissionBlockNumber` in v497 is during full subnet dissolution in pallets/subtensor/src/subnets/dissolution.rs#L430 (`FirstEmissionBlockNumber::<T>::remove(netuid);`). (Root-only `AdminUtils::sudo_set_subtoken_enabled` at pallets/admin-utils/src/lib.rs#L2081-L2096 only toggles `SubtokenEnabled` during the admin window and does not clear `FirstEmissionBlockNumber` or `SubnetState`.)

## Companion step: burn weight row (set before the start by the owner hotkey)

| Field | Value |
|---|---|
| call | SubtensorModule.set_weights(netuid=57, dests=[0], weights=[65535], version_key=0) |
| call_data_hex | 0x0700390004000004ffff0000000000000000 |
| call_hash | 0x63442ee12c03a5d70766b8ee0390bf557aa91cafcb5116becf320f6aa10ff78f (recomputed, equal to the signing sheet) |
| signer | subnet owner hotkey 5Dy68uqWebBbN6cKPUFAJk3CNzWcMXYUYcw4i5dLCavoZGbv (public key 0x542ffeee2ca0cd51a9d1710de084c2457ac708849fdf4367f081f6b05eac9e34) |
| fee payer | 5Gjff3UBSJQLeCNTdme1Cb5E7SiePiw6QHFsZhJz8JScpkoi (actual fee 0; pays_fee No) |
| effect | UID 8 puts its full weight on UID 0 (event SubtensorModule.WeightsSet for subnet 57, UID 8) |
| executed block / extrinsic | block 9637077 (hash 0x6d5b7be2767a13b287d9beb7f3d82bcf19360dde56e9dba4fd154f9edb0ca6ab), extrinsic index 21 (9637077-21), extrinsic hash 0xefc597b8105ee647a6812e6a4a614ccfd7be9eb39cdaf4fcae01bf78262bcc2a, result ExtrinsicSuccess, finalized true |

## Checks before the call

| # | Check | Result |
|---|---|---|
| P4 | Burn row stored before the start | Weights(57, UID 8) = [(0, 65535)] at block 9637080 (hash 0xc514b21c8cf387746d82438c919e30ebfdc7f83a9848da76bd27e1e90ddb096c, runtime 497), the block before the start call |

## Announcement and wait

| Field | Value |
|---|---|
| record_commit | filled in the commit after publication |
| announced_utc | none before execution (one-time exception) |
| announcement_links | none before execution (one-time exception) |
| waiting_period | waived for this call only (one-time owner exception) |
| earliest_send_utc | not applicable |
| planned_block | not announced in advance |

## Owner exact GO

| Field | Value |
|---|---|
| go_utc | 2026-12-02 21:57Z |
| go_text | "yes, for this time only: GO SN57 tonight: waive record-first and T5-before-start; burn row via proxy, then I sign start_call." - [owner] |
| go_matches_call_hash | false - the GO came before this record was public (exception) |

## Executed

| Field | Value |
|---|---|
| block_number | 9637081 |
| block_hash | 0xd114b1d89eaf1dfa5f575cc43959024ba75ba2db88ffdf3d90a7cf19df4304df |
| extrinsic_index | 25 (reference 9637081-25) |
| extrinsic_hash | 0x8c9d88df2879d4d86bda2893288740ff190384a8161e4a090fc13cb62cdd0d55 |
| signer | 5Gjff3UBSJQLeCNTdme1Cb5E7SiePiw6QHFsZhJz8JScpkoi (equals origin) |
| result | ExtrinsicSuccess |
| events | Balances.Withdraw 172344; SubtensorModule.FirstEmissionBlockNumberSet (57, 9637082); Balances.Deposit 0; TransactionPayment.TransactionFeePaid 172344 (tip 0); System.ExtrinsicSuccess |
| finalized | true (block 9637081 <= finalized head 9639961) |
| readback | FirstEmissionBlockNumberSet event value 9637082 |

## First emission epoch (read-only)

| Block | Read |
|---|---|
| 9637381 | MinerBurned(57) = 0 (block hash 0xb38766d9090d66738272980ffc0a38db4e50c5772ed01d560eba37d0e3799b6f) |
| 9637382 | MinerBurned(57) = 4294967296 fixed-point bits = 1.0 (block hash 0x61cf9a5c0a94f0d9afb18b79e26e77926cf62aa78c9f3bb5ff9e0c0d570a65ae) |

The first emission epoch ran at block 9637382 with the burn row in place, and the whole miner share of that epoch was burned.

## Corrections

none

## Files of this record

- 0001-sn57-start-call.md (this file)
- 0001-sn57-start-call.json - pending-change file (RECORD-FORMAT s6), built from the values above
- 0001-sn57-start-call.json.sig - signature by the records-only key

Not investment advice, an offer, or a promise of value.

END OF FILE
