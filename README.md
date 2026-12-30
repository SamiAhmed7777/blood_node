# blood_node

A Bitcoin mainnet header sync in pure Blood — a bounded historical sync from the genesis
block, up to `MAX_BATCHES` (5) `getheaders` requests of at most 2000 headers each (so at most
10,000 headers per run, and the run stops earlier on a short or empty reply). It connects to a
real peer, performs the `version` / `verack` handshake, asks for headers, and hands every header
to the validation rules of the packages below — parent linkage, difficulty retarget at every
2016-block boundary, median time past, and proof-of-work.

It is an end-to-end demonstration that the Blood packages below compose into something that talks to the
actual network:

- [blood_wire](https://github.com/SamiAhmed7777/blood_wire) — P2P message framing and codecs
- [blood_spv](https://github.com/SamiAhmed7777/blood_spv) — header parsing, PoW targets, hashing
- [blood_chain](https://github.com/SamiAhmed7777/blood_chain) — retarget, chainwork, median time
- [blood_daemon](https://github.com/SamiAhmed7777/blood_daemon) — the profile-driven header chain

## What it does when run

```
$ blood build && ./blood_node
blood_node: connecting to mainnet peer...
peer version 70017 /Satoshi:32.1.0/
height 2001 hash 00000000dfd5d65c9d8561b4b8f60a63018fe3933ecb131fb37f905f87da951a
height 4001 hash 00000000922e2aa9e84a474350a3555f49f06061fd49df50a9352f156692a842
height 6001 hash 00000000dbbb79792303bdd1c6c4d7ab9c21bba0667213c2eca955e11230c5a5
height 8001 hash 0000000094fbacdffec05aea9847000522a258c269ae37a74a818afb96fc27d9
height 10001 hash 0000000099c744455f58e6c6e98b671e1bf7f37346bfd4cf5d0274ad8ee660cb
blood_node: synced 10000 headers from the live network
```

This output is a host transcript from one real run against `70.166.87.132:8333`, not a
deterministic test: the header hashes are fixed by the chain, but the peer answering is not.

Those hashes are the real Bitcoin mainnet hashes at those heights (block 10000 is
`0000000099c744455f58e6c6e98b671e1bf7f37346bfd4cf5d0274ad8ee660cb`, confirmed against
blockstream.info). The run crosses four difficulty adjustments (2016, 4032, 6048, 8064), so the
retarget rule is exercised against real data, not just synthetic vectors.

## How it works

1. The chain is seeded with the Bitcoin genesis header, hardcoded in the binary and trusted by
   hash — the same way every full node treats a genesis block.
2. The binary opens a TCP connection with `std.os.tcp_connect` (the only reason the package
   declares `ffi: Ffi {}`), sends `version`, and answers the peer's `version` with `verack`.
3. Once both `version` and `verack` have arrived, it sends `getheaders` with the genesis hash as
   the locator.
4. Each `headers` reply is parsed and every header is appended through
   `blood_daemon.append`, which enforces linkage, the required `bits` (the retarget value at
   boundaries), median time past and proof-of-work. A bad header aborts the run.
5. It sends `getheaders` only after both `version` and `verack` have arrived from the peer, then
   keeps asking from the new tip until it has made `MAX_BATCHES` (5) requests or the peer sends a
   short (under 2000) or empty batch. `ping` is answered with `pong`.

The validation rules themselves live in the dependency packages, not in this repo:
`blood_spv.check_pow` / `parse_header` / `header_hash`, `blood_chain`'s retarget and median time,
and `blood_daemon.append`. This binary is the wiring: socket, handshake, `getheaders`, and the
loop that feeds replies into those rules.

The peer address is a constant at the top of `main.blood` (`PEER_A`..`PEER_D`, `PEER_PORT`); change
it to sync from a different node. There is no DNS seed lookup and no fallback peer: if that one
address is down the run fails with a connect error. The locator is always a single hash (the tip,
or genesis for the first request) with a zero stop hash, which is enough for this linear sync but
is not a general locator policy for a peer that serves competing branches.

## Build and run

```sh
blood pkg add github:SamiAhmed7777/blood_node@v0.1.0   # or clone and `blood pkg lock`
blood check    # ok
blood test     # 7 passed, 0 failed
blood lint     # 0 findings
blood build    # builds ./blood_node
./blood_node
```

## Tests

`node_tests.blood` covers the pieces that can be checked offline: the hardcoded genesis header
hashes to `000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f`, it meets its own
proof-of-work target, a fresh chain accepts it as height 1, the decimal and display-order hex
helpers render correctly, `getheaders` is asked for only once both `version` and `verack` have
arrived, and the request bound stops at 5 `getheaders` requests in total (a sixth is impossible).
The live sync is exercised by running the binary against a peer; it is not a deterministic test.

## Status: honest scope

This is a **header-sync demo binary, not a full node**. What it does not do:

- no block or transaction download (`getdata` / `block`), no UTXO set, no mempool
- no script validation, no mempool acceptance, no relay
- no listening socket, no peer discovery, no persistence — the chain lives in memory for one run
- no chain reorganisation handling (a single chain only; no chainwork comparison across branches)
- the demo peer list is a single hardcoded IPv4 address; there is no DNS seed lookup

Pre-alpha and unaudited. It validates headers, not payments.

## Independent review

MiniMax (model `MiniMax-M3`) reviewed this package twice; both verbatim responses and the sha256
of every file each pass saw are in [REVIEW-minimax.md](REVIEW-minimax.md) (first pass) and
[REVIEW-minimax-r2.md](REVIEW-minimax-r2.md) (second pass).

First pass found no bug in the formatting helpers or the genesis bytes and raised: an
order-dependent handshake; `getheaders` sent before the peer's `version`; README overstating the
batch limit; validation rules living in the dependencies; the single hardcoded peer; the
single-hash locator. All are fixed or stated above.

Second pass confirmed those fixes and raised two more, both applied:

- a `headers` reply with more than 2000 entries was accepted → `got > 2000` now fails with
  `Error.TooManyHeaders`;
- "proven" overstated what a live run shows → README says "demonstration" / "exercised".

## Related

- [blood_wire](https://github.com/SamiAhmed7777/blood_wire)
- [blood_spv](https://github.com/SamiAhmed7777/blood_spv)
- [blood_block](https://github.com/SamiAhmed7777/blood_block)
- [blood_chain](https://github.com/SamiAhmed7777/blood_chain)
- [blood_daemon](https://github.com/SamiAhmed7777/blood_daemon)

MIT licensed.
