# Independent review by MiniMax (MiniMax-M3) — second pass

Reviewer: MiniMax-M3 via https://api.minimax.io/anthropic/v1/messages
Requested by: the authoring agent, after applying the first-pass findings.
Reviewed at: 2026-12-30T15:41:57Z
Usage: {"input_tokens": 6196, "output_tokens": 471, "cache_read_input_tokens": 0, "service_tier": "standard"}
Message id: 07845941bc041480692893c9f3d35b4e

Files reviewed (sha256):
- main.blood  974cb42fd628df0175385eef15acc826de02877bc924fd54bad5eb6e9060b99a  (9392 bytes)
- node_tests.blood  f66dcf357fee3e91b83a8f0721ecbb5bda83c2b25262ab633eddb7d72f9b8ab0  (2463 bytes)
- package.blood  f0de3c2820356d3d86a4795244a1b7c986c8721faa189aa9dee19525e3482b39  (462 bytes)
- README.md  26128c485a230d353d2657ea6ea63beb7ee395bcf674a0e545020f25ce9855ae  (6202 bytes)

## Response (verbatim)

**(a) Prior points**

- **Handshake ordering:** Fixed. `getheaders` is sent only after both peer `version` and `verack` are observed, independent of arrival order.
- **README batch claim:** Fixed: at most five requests, at most 10,000 headers, with early termination on a short/empty reply.
- **Validation delegation:** Honestly stated. Validation is delegated to named dependencies; this package alone does not prove those rules are correct.
- **Hardcoded peer / single-hash locator:** Honestly stated as limitations.
- **“End-to-end proof”:** **Still overstated.** A successful live run is evidence of integration, not proof of correctness, and the shown output/hashes are not independently verified by this package. “The live sync is proven” should be softened to “demonstrated/exercised.”

**(b) Request bound**

Yes, under the intended full-reply path: requests 1–5 are sent, the fifth reply is consumed, and no sixth is sent.

But the implementation does **not guarantee “at most five” in all states**. `sent` is incremented only after `ask_headers` returns successfully. If sending request N fails, the program exits, so that is harmless. More importantly, the top condition `sent > MAX_BATCHES` is wrong/redundant; correctness comes from `may_request_more`. The helper test does not model the actual socket loop, and its comment (“request 1 is sent by the handshake”) is misleading: it is sent after the handshake.

**(c) New correctness bugs**

- **Major:** `may_request_more` decides based on `got >= 2000`, but `decode_headers` may return **more than 2000 headers** if the peer sends an oversized payload. Bitcoin `headers` messages are expected to contain at most 2000, but the peer is untrusted. The code accepts and validates all extra headers while treating the reply as one batch. Enforce the protocol maximum of 2000; reject excess.
- The README’s “at most 2000 headers each” is therefore not enforced by this package.
- `ready_to_ask` and the outer `sent > MAX_BATCHES` do not materially improve correctness; the latter should be `>=` if retained.

