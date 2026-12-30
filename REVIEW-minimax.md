# Independent review by MiniMax (MiniMax-M3)

Reviewer: MiniMax-M3 via https://api.minimax.io/anthropic/v1/messages (Anthropic-compatible endpoint)
Requested by: the authoring agent, as the MiniMax half of the operator's directive to work on Blood tasks with MiniMax.
Reviewed at: 2026-12-30T14:18:36Z
Usage: {"input_tokens": 4927, "output_tokens": 594, "cache_read_input_tokens": 128, "service_tier": "standard"}
Message id: 078445b2245c97fa522ea10fe1b60123

Files reviewed (sha256):
- main.blood  6ba12bcd1e705d44b0f5f7f2fc58034b7556e6e631a6cfc8f86a8e9a4eca59e4  (8302 bytes)
- node_tests.blood  8cf5a73a0537b6c18dba260cf4b61310ad55343a1814133bb8d28cb71f065dd4  (1308 bytes)
- package.blood  f0de3c2820356d3d86a4795244a1b7c986c8721faa189aa9dee19525e3482b39  (462 bytes)
- README.md  87ad86c276f2e83800fdb58a525352f5747aca41b9edc985e1deb997df7d6697  (4289 bytes)

## Response (verbatim)

The package has several blocking correctness issues and misleading claims.

1. **The handshake is incomplete and order-dependent.** `main.blood:216-231` sends `version`, but only sends `verack` after receiving the peer’s `version`. Bitcoin peers commonly send `version`, then wait for the local `version`/`verack` exchange before sending `verack`; more importantly, this code ignores the peer’s `version` until it arrives, but does not handle a peer sending `verack` first or reject invalid version messages robustly. The README’s “performs the `version` / `verack` handshake” is therefore stronger than the implementation guarantees.

2. **`getheaders` is sent before the peer’s handshake is fully established.** `main.blood:226-231` sends `getheaders` upon any `verack`. If the peer’s `version` has not arrived, the request is sent prematurely. The protocol requires exchanging `version` and `verack` before requesting headers.

3. **The batch limit is not what the README says.** `MAX_BATCHES = 5`, and the loop allows up to five batches, but each batch may contain fewer than 2000 headers. The README says “up to `MAX_BATCHES` (5) batches of 2000 headers”; the implementation can stop after a short batch, and its counter is incremented only when another request is sent. This is a README/behavior mismatch.

4. **The claimed “real consensus” validation is delegated to opaque dependencies.** `main.blood:241-244` merely calls `blood_daemon.append`; the actual implementations of linkage, retargeting, median-time, and PoW checks are not present in this package. The README’s wording (“which enforces…”, “real consensus rules”) cannot be established from this code alone. Given this is an unaudited pre-alpha package and the dependency sources are external, this is a serious review limitation, not proof that the rules are correct.

5. **The peer is not guaranteed to be a mainnet node.** `main.blood:15-18, 206-207` uses a single hardcoded IP, with no DNS discovery or fallback. If unavailable, the binary simply fails. The README says “connects to a real peer,” not that it will connect successfully.

6. **`getheaders` locator behavior is incomplete.** `ask_headers` uses only the current tip and a zero stop hash (`main.blood:166-179`). This can work for a small linear sync, but is not a robust locator policy for peers returning forks or batches; the README acknowledges no reorganization handling, but should also state the resulting limited fork behavior.

No outright bug is visible in the formatting helpers or genesis bytes from the supplied code, but the advertised end-to-end proof and consensus-validation claims are not substantiated by this package alone.
