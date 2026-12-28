# Record 0002 - RoaEscrow escrow contract deployment on finney (chain 964) and the 500-rao canary

**Notice - how this record differs from the normal process.** This record is **not an owner call**. The
other records in this repository describe a Substrate call signed by the ROA subnet owner coldkey. This
one records an **EVM contract deployment on finney (Bittensor EVM, chain 964)** followed by one invited-payer
canary job, executed by ROA deployer/role EOAs. It is published **after execution**, under the Owner's
GO of 2026-12-28 22:43 UTC. The format fields that describe a SCALE-encoded pallet call are **null**
(not applicable).

**Outside audit is WAIVED for this deployment** by the Owner (2026-12-28 22:01Z). In its place a
byte-diff self-check of the deployed runtime against the audited source artefact was run and PASSED.
It is a self-check, not an outside audit.

**Where the facts come from.** All chain values were read, read-only, from the public 964 RPC
`https://lite.chain.opentensor.ai` (chainId 964) and finney substrate (`wss://entrypoint-finney.opentensor.ai`).
Anyone can re-read them from the chain.

## Header

| Field | Value | Source |
|---|---|---|
| record | 0002 | sequence |
| kind | escrow-contract-deploy (not an owner call; EVM contract deployment on chain 964; published after execution) | this notice |
| status | executed | chain reads below |
| network | finney (EVN chain 964) | RPC eth_chainId = 0x3c4 |
| genesis_hash | 0x2f0555cc76fc2840a25a6ea3b9637146806f1f44b090c175ffde2a7e5ab36c03 | finney block 0 |
| runtime_spec_version | 497 | finney |
| contract | RoaEscrow 0x86fc187fbf771302737916e8e9dbdf8a859cb3a9 | eth_getCode (runtime 11546 B) |
| source | commit e1f1b07c8d8bb1a3d1b7ae355fc36271c165d41a, tag escrow-v3.1-floor-adapt-20261228 | repo |
| source sha256 | da887448b8d5054b8a3e51107ccaf0cbb7956cd28fb46dcb961edd0be9976668 (RoaEscrow.sol) | repo |

## Constructor (FLOOR SET)

| Arg | Value |
|---|---|
| pauser | 0x781E98A9334274aEEb09eEd4008Ac8A40289074b |
| treasuryKey | 0x3923a38B25bC2B5381919D6bd5F9cFC3a980EBCf |
| disputeKey | 0x8F3C7C70FeaA3DD60e4A16AC3fA42D89fE6658e4 |
| treasury | 0x0110A79E314988a1DdED6EF06AaB68d30A2E37ce |
| feeBp | 1000 |
| depositThreshold | 24999000000000 (24,999 rao) |
| minDisputeFee | 500000000000 (500 rao) |
| maxHeld | 99000000000000000000 (99 TAO) |

## Executed

| Field | Value |
|---|---|
| tx | 0xd95772bf30b7ab2ce027be82b3d7b6a0717b32d285c575c7887dc1d10bd04366 |
| block | 9824524 (hash 0x58ee2fffa44dea53b1cfd6283f33fb0f06e3bf8525fa3844971cfb65d59a6315) |
| status | 0x1 (success) |
| gasUsed | 2720511 |
| deployer | 0xa87c7ecdf6Ae943eC43a33c28F0860083A781025 |
| contractAddress | 0x86fc187fbf771302737916e8e9dbdf8a859cb3a9 |

## Post-deploy read-backs (all PASS)

| Getter | Value |
|---|---|
| feeBp | 1000 |
| depositThreshold | 24999000000000 |
| minDisputeFee | 500000000000 |
| maxHeld | 99000000000000000000 |
| RAO | 1000000000 |
| MIN_CONTRACT_CALL_VALUE | 500000000000 |
| paused | false |
| openToAll | false |
| held | 0 |
| owed | 0 |
| solvent | true |
| disputeKey | code 0x, balance 0, nonce 0 (pristine) |

## The 500-rao canary (invited payer only)

| Step | Signer | Tx |
|---|---|---|
| setInvited(canaryPayer,true) | pauser-964 | 0xbecb8750ac1b02d2136d0bbe952052fa40e4b667d9881a336d6ce8682f68fd76 |
| fund 500 rao | canaryPayer-964 | 0xa7d94cdc02026986913f6c300a0657c64821c53d033fdfbb247a2d331266f4bc |
| deliver | canarySupplier-964 | 0xfcb66532a5dee5f3639d145bd6c46d8cc9c6d85f912722dc47a6dff4548ecc10 |
| accept | canaryPayer-964 | 0xdb18b01b0a29e41c41af4a62f7adb0f5948a9fdbf67ba73179991ae1a3e8a9e0 |
| settle | relayer-964 | 0x2fd611fa01c5344ffd5c83ef4e54f6ba936fb211cc90a23c926dadbb57debac1 |
| withdraw (supplier) | canarySupplier-964 | 0x2c8f341114f6742b4ace86aaa69e704a8aea7a7600a01cf9cb60fb82b9057273 |
| withdraw (treasury) | treasury-964 | 0x1e05ff0a70f79866ef2bfc8719492b01d980ed26c6b98157b2446a28d74980b5 |

After settle: credits supplier 450000000000 rao (450 rao), treasury 50000000000 rao (50 rao), payer 0.
Final: held 0, owed 0, solvent true, credits 0.

## Checks before the deploy

| # | Check | Result |
|---|---|---|
| C-M2 | ED-seeding preflight (System.Account free >= 500 rao and EVM balance >= 500000000000 wei per role; code-free; nonces match; dispute key pristine) | PASS at block 9824517 (manifest sha256 bc54ccf515af396664abf935270e8bd4d8317a9dc84ec084b3c8ad5c56637356) |
| T1 | sub-floor eth_call negatives | 0 -> NoValue 0xf2365b5b; 1 -> NotWholeRao 0x89b47855; 1e9/1e11/4.99e11 -> BelowMinCallValue 0xd8bc0485; 499999999999 -> NotWholeRao; 500-rao control returns a job id |
| R3 | byte-diff self-check (audit waived) | 407 differing bytes all inside 19 address slots + chain-id 0x03c4 + domainSeparator; 0 uncovered -> PASS |

## Published operating limits (Doc 34 section 2 condition 6)

| Field | Value |
|---|---|
| global maxHeld | 99 TAO (99000000000000000000 wei) - contract-enforced |
| per-job ceiling | 0.1 TAO (100000000000000000 wei) - **PROVISIONAL** operating limit, not a contract check; the final figure awaits the UAE lawyer's DIFC Small Claims number |
| invited payers | one: 0x3514c4C2C384b8e876BeEF057E177879c4DA1871 |
| openToAll | false - no public payer admission has occurred |

## Owner exact GO

The Owner typed the GO line at 2026-12-28 22:43 UTC. Verbatim opening: "GO 964 ESCROW DEPLOY — commit
e1f1b07c8d8bb1a3d1b7ae355fc36271c165d41a (tag escrow-v3.1-floor-adapt-20261228), source sha256
da887448b8d5054b8a3e51107ccaf0cbb7956cd28fb46dcb961edd0be9976668, runtime 11,546 bytes, chainId 964, RPC
https://lite.chain.opentensor.ai, deployer 0xa87c7ecdf6Ae943eC43a33c28F0860083A781025 (account label deployer-964);
constructor FLOOR SET: feeBp 1000, depositThreshold 24999000000000, minDisputeFee 500000000000,
maxHeld 99000000000000000000; roles fresh EOAs ...; invited payer exactly one
0x3514c4C2C384b8e876BeEF057E177879c4DA1871, per-job ceiling 0.1 TAO provisional; ...openToAll stays false, no
openToAllPayers; ... read-backs per runbook section 7 must all pass ...".
Full text: owner-gos/964-DEPLOY-GO-20261228-2243.txt.

## Corrections

none

## Files of this record

- 0002-964-escrow-deployment.md (this file)
- 0002-964-escrow-deployment.json
- 0002-964-escrow-deployment.json.sig

Not investment advice, an offer, or a promise of value.
END OF FILE
