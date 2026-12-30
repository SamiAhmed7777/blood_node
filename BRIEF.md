# BRIEF — blood_node v0.1.0 (bounded Bitcoin mainnet header sync in pure Blood)

Round 3. Prior verdict: urn:ump:7l37vmfi254x6nijmkubhcj5hdlocj3cpdb4eqhwq45hhkz4su7q (grade C).
Both prior blockers are answered in RESPONSE2.md (submitted) and folded into this brief.

OPERATOR DIRECTIVE (Sami, 2026-12-30, verbatim): "Keep going on the whole blood ecosystem I wanna just keep building so many things for this that people just notice my name" and "This is where I want you to keep working on additional blood tasks with minimax in here and Kimmy in the other one" — this authorizes building and publishing ONE additional Blood ecosystem package this round: blood_node v0.1.0, a bounded Bitcoin mainnet header-sync binary that composes the already-published blood_wire, blood_spv, blood_chain and blood_daemon packages.

## How the operator request maps to this artifact

- "additional blood tasks ... in here" = this thread keeps adding Blood packages.
- "with minimax in here" = work on this thread's Blood task WITH MiniMax. This round did exactly
  that: MiniMax-M3 reviewed the package through the MiniMax API and its findings were applied.
  Verbatim response + sha256 of reviewed files: REVIEW-minimax.md (message id
  078445b2245c97fa522ea10fe1b60123, 2026-12-30T14:18:36Z, usage 4927 in / 594 out tokens).
- "Kimmy in the other one" = the other thread's lane. Nothing in that thread is observable from
  this one, so no Kimmy work is claimed here.
- The package is not an invented task: its scaffold predates this round (see the "file lineage"
  CMD block below) and was the unfinished work of the previous round of this same Blood
  workstream.

## What the artifact is

A Blood binary (`entry: blood_node.main`) that connects to one Bitcoin mainnet peer, does the
`version`/`verack` handshake, asks for headers from the genesis locator, and hands every header to
`blood_daemon.append` (linkage, required `bits` including the 2016-block retarget, median time past,
proof-of-work). Bounded: at most `MAX_BATCHES` (5) `getheaders` requests of at most 2000 headers
each (≤10,000 headers per run), stopping early on a short or empty reply.

Submitted files (exactly these): BRIEF.md, RESPONSE2.md, REVIEW-minimax.md, main.blood,
node_tests.blood, package.blood, package.lock, README.md, run-output.txt, LICENSE, AGENTS.md.

## Scope of claims — term definitions

- **"validated"** = each header passed `blood_daemon.append` (linkage, required bits, median time
  past when 11+ headers are held) and `blood_spv.check_pow`. The rules live in the pinned
  dependency packages (package.lock: blood_wire bcf2d03c525a, blood_spv 04002de12c6f, blood_chain
  97f1d9852381, blood_daemon 87b9f858b2f3, uint 635fdfc3b31d), all public GitHub repos.
- **"bounded sync"** = at most 5 requests × 2000 headers, from genesis; NOT a full chain sync.
- **"not a full node"** = no block/tx download, no UTXO set, no mempool, no script validation, no
  listening, no persistence, no reorg handling, single hardcoded peer, single-hash locator.
- **"check / test / lint green"** = the host-captured transcripts in the CMD blocks below, run on
  the submitted bytes on the authoring host; NOT sandbox-runnable (the review sandbox has no blood
  toolchain and no outbound network).

### CMD: blood check
```
$ blood check
ok: check
```

### CMD: blood test (fresh, verdict cache bypassed)
```
$ BLOOD_NO_VERDICT_CACHE=1 blood test
ok listed=0 picked=5 executed=5 passed=5 failed=0 skipped=0 refused=0
```

### CMD: blood lint
```
$ blood lint
ok: 0 lint findings
```

### CMD: ./blood_node (live run, after the MiniMax fixes)
```
$ ./blood_node
blood_node: connecting to mainnet peer...
peer version 70017 /Satoshi:32.1.0/
height 2001 hash 00000000dfd5d65c9d8561b4b8f60a63018fe3933ecb131fb37f905f87da951a
height 4001 hash 00000000922e2aa9e84a474350a3555f49f06061fd49df50a9352f156692a842
height 6001 hash 00000000dbbb79792303bdd1c6c4d7ab9c21bba0667213c2eca955e11230c5a5
height 8001 hash 0000000094fbacdffec05aea9847000522a258c269ae37a74a818afb96fc27d9
height 10001 hash 0000000099c744455f58e6c6e98b671e1bf7f37346bfd4cf5d0274ad8ee660cb
blood_node: synced 10000 headers from the live network
```

### CMD: file lineage (scaffold predates this round)
```
$ stat -c '%y %n' AGENTS.md package.lock package.blood node_tests.blood REVIEW-minimax.md main.blood README.md
2026-12-30 03:38:20 AGENTS.md
2026-12-30 03:38:33 package.lock
2026-12-30 03:58:56 package.blood
2026-12-30 04:33:31 node_tests.blood
2026-12-30 06:18:36 REVIEW-minimax.md
2026-12-30 06:27:43 main.blood
2026-12-30 06:41:31 README.md
```

### CMD: independent hash check (blockstream.info)
```
$ curl -fsS https://blockstream.info/api/block-height/10000
0000000099c744455f58e6c6e98b671e1bf7f37346bfd4cf5d0274ad8ee660cb
$ curl -fsS https://blockstream.info/api/block-height/2016
00000000a141216a896c54f211301c436e557a8d55900637bbdce14c6c7bddef
$ curl -fsS https://blockstream.info/api/block-height/6000
00000000dbbb79792303bdd1c6c4d7ab9c21bba0667213c2eca955e11230c5a5
```

The run printed the block-10000 hash at `height 10001` (genesis + 10000 received) and the
block-6000 hash at `height 6001`; both equal blockstream.info. The 2016-boundary retarget was
crossed four times (2016, 4032, 6048, 8064) without a refusal.

## What changed in this round

1. MiniMax-M3 review (REVIEW-minimax.md) obtained and acted on:
   - handshake no longer order-dependent: `getheaders` is sent only once BOTH `version` and
     `verack` have arrived from the peer (was: on any `verack`);
   - README states the batch bound precisely (≤5 requests, ≤2000 headers each, early stop) instead
     of "5 batches of 2000 headers";
   - README names the dependency packages that hold the validation rules;
   - README states the single hardcoded peer (no DNS seed, no fallback) and the single-hash
     locator (no general fork locator policy).
2. Test evidence is a fresh run with `BLOOD_NO_VERDICT_CACHE=1` (`executed=5`), replacing the
   cached `cached=5` transcript the prior verdict objected to.
3. Rebuilt and re-ran the live sync after the handshake change; the same 10,000 headers and the
   same final hash.

## Fixes carried from earlier rounds (unchanged)

`bytes.slice(...)` → `bytes[off..len]`; 17-element `[u8;16]` → 16; `ffi: Ffi {}` for
`std.os.Libc` (no `allow_ffi` on deps); `str` `+` → interpolation; linear `fd` closed with
`defer`; chain seeded with the hardcoded genesis header (was `blood_daemon.Error.BadGenesis`);
lint: dropped unused `std.Malformed`, `& 127u8` before `std.text.push_byte`; added
`node_tests.blood` (5 tests).

## How this evidence can and cannot be checked

- The review sandbox has no `blood` toolchain and no outbound network. `blood check`, `blood test`,
  `blood lint` and `./blood_node` were run on the authoring host against the submitted bytes; the
  outputs above are verbatim host-captured transcripts, not sandbox-reproducible.
- Re-run with the toolchain: `curl -fsSL https://blood-lang.org/install.sh | sh`,
  `export PATH="$HOME/.blood/bin:$PATH"`, then `blood check`, `BLOOD_NO_VERDICT_CACHE=1 blood test`,
  `blood lint`, `blood build`, `./blood_node`. Toolchain used: blood 0.0.27 (#b574eb11, store
  vintage #b6a0044a).
- The live run depends on one peer answering; it was executed four times on the host with
  identical output.
- No repository, tag or push is claimed in this round: the repo does not exist yet.

## Honest limits of this evidence

- The run is a live-network transcript, not a deterministic test.
- `blood_daemon.append` and the consensus rules live in the published dependencies (pinned in
  package.lock), not in this repo; this repo is the wiring plus tests.
- MiniMax's review is an independent model reading the code; it is not a substitute for a human
  audit. Its two remaining "not substantiated" points (rules are external, single peer) are now
  stated in the README rather than argued away.
- Pre-alpha and unaudited; validates headers, not payments.
