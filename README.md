# Forter — Sensor Teardown (Wish.com deployment)

Forter's fraud sensor seals its `/events` telemetry with **AES-256-CTR using a key hardcoded in the client bundle** — recover it once and every visitor's fingerprint decrypts to plaintext JSON. The kicker: that same key survived a full re-minification from the Oct-31 to the Dec-03 build, so any build decrypts any blob. The transport provides *zero* integrity because the key ships to every visitor. And underneath the crypto wrapper sits a genuinely wide sensor: a named **AI-agent-browser detector**, a cross-realm `Worker`/`srcdoc` sandbox, an active anti-debug layer, and a `T1…T100` battery that censuses WebGPU, DRM/EME, SpeechSynthesis, MIDI, Gamepad, USB, and XR.

---

## At a Glance

| | |
|---|---|
| **Read** | 🟢 Full 19-signal plaintext via recovered static AES-256-CTR key |
| **Tamper** | 🟢 Decrypt → modify → re-encrypt round-trip proven (locally) |
| **Mint** | 🟡 Payload forgeable; `pow` token is server-issued, not minted |
| **Verdict** | ⚪ Not tested — read-only pass, no live scoring acceptance measured |
| **Proof model** | Client assembles fingerprint → sensor seals with static AES-256-CTR → server-issued PoW (`num=4096`) as a beacon-emission cost gate |
| **Reviewed grade** | 7 |
| **Scope** | wish.com (ContextLogic) deployment; no account data touched |
| **Atlas** | [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · [Ecommerce Fraud & Risk dossier](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/03-ecommerce-fraud-and-risk.md) · [Integration & API shapes](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md) · [Quirks & Novelties](https://github.com/JWally/dfp-redteam-index/blob/main/guides/QUIRKS_AND_NOVELTIES.md) · [Proof Models & Crypto](https://github.com/JWally/dfp-redteam-index/blob/main/guides/PROOF_MODELS_AND_CRYPTO.md) |

---

## How It Works & Integrates

The classic fraud-sensor shape, observed on Wish:

```
wish.com → <acct>.cdn4.forter.com/sn/<acct>/script.js     (sensor, 593 KB)
        → cdn123.forter.com/?u=<site>&v=2                  (config probe)
        → cdn0.forter.com/<acct>/<site>/prop.json          (config, encrypted c:)
        → POST cdn3.forter.com/events                      (fingerprint — sendBeacon Blob)
        → POST cdn0.forter.com/.../wpt.json                 (timing — plaintext JSON)
        → sets forterToken cookie                           (site-scoped)
```

| Endpoint | Body | Readable? |
|---|---|---|
| `cdn3.forter.com/events` | Blob (sendBeacon) | **encrypted** (`Be` magic) |
| `…/wpt.json` | `{"wpt":37.1,"sct":46.1,"dlt":11.5}` | ✅ plaintext |
| `…/prop.json` | `{"c":"uw/4wdd6bG4=","d":3,"v":"2"}` | config (encrypted `c`) |
| `cdn123.forter.com/?u=&v=2` | tiny | response |

**The `forterToken` cookie** carries a `<site_id>_<ts>__<b64:16B>_-<chk>-v2` envelope — a 32-hex site id, unix ms, a high-entropy 16-byte base64 payload (a key/token), a checksum, `-v2`. The fingerprint does **not** ride in the cookie; it's the `/events` body. The sensor also caches config under the localStorage key `ftr__config`.

**Server API shape.** On the merchant side, Forter is a synchronous decision call: `POST /v2/orders` returns `{status, transaction, action approve/decline/not reviewed, reasonCode, recommendations[], additionalTags}`. The client artifact (`forterToken`) is embedded inside the merchant's own request body, and the merchant backend makes the decision call at the moment of consequence (login, checkout, account-create). The vendor's guarantee is the point — it accepts full order context and backs the verdict financially. What the backend *withholds* from the client is the actual scoring: the client only ever sees the PoW challenge and the sealed envelope, never the verdict logic.

---

## How We Took It Apart

**The chokepoint was the `sendBeacon` boundary** — the only place the body is visible before it leaves the page.

- **First pass (2026-10-31):** captured the `/events` blob and read the `Be` prefix as an envelope header. Wrong — it's just the first ciphertext bytes (out length == in length).
- **The decrypt (2026-11-01):** recovered the **static 32-byte AES-256 key from the sensor's static init** and confirmed it live by hooking `crypto.subtle.importKey`/`encrypt` on the real sensor — runtime key bytes match the static init exactly.
- **The deep static pass (second audit):** walked the whole 593 KB bundle. The crypto wrapper is the least interesting part — the sensor is a cross-realm execution harness (blob `Worker` + `srcdoc` iframe running `createObjectURL('application/javascript')` that defines `self.md5`), an active anti-debug layer (`debugger;` canary + `Error.prepareStackTrace` hook), and a named AI-agent-browser detector.

The crypto, recovered from the sensor:

- `n9M = new Uint32Array([-U_O,-k6b,-S$q,-i8j,F9G,-J27,H0g,-R1P])` — a static 32-byte AES-256 key, imported as `raw` via `crypto.subtle.importKey`.
- Counter (16 bytes, also static): `aa 3b a7 1f f1 57 dc b6 ea 1b fe 78 8d 1e 70 0b`.
- Flow: **telemetry JSON → gzip → AES-256-CTR → wire blob**. No per-request random IV, no asymmetric wrapping for the events channel.

What stayed opaque: nothing material about the payload. The round-trip is proven locally; live scoring acceptance was not tested.

---

## Signals, Tells & Live Behavior

19 top-level action records per event, in this exact list ordering:

```
language, time, browser, plugins, load, cfp, hdls, ipfi, mcon, opd,
rndrtl, scr, wgp, jsm, stm, webgl, wrtc, imm, pow
```

Envelope fields: `bcn` (beacon id), `si`, `powt`, `userId`, `userAgent`, `url`, `refer`. Internal action tags beyond the public 19 (`nopx`, `fpi`, `insertPC`) also appear in the bundle.

**The 19-record list is the shallow view.** Each record fans out into a much wider probe surface:

- **`opd` is the AI-agent detector.** It emits `{isAiAgent, isAiBrowser, aiAgentBrand}` and ships a hardcoded brand table: `grokbot`, `perplexity`, `perplexity_comet`, `magnitude`, `skyvern`, `browserUse`, `browserbase`, `director`, `stagehand`. It also greps for `__stagehandInjected` and Perplexity Comet's `[id^="pplx-agent-"]` / `#pplx-agent-0_0-overlay-stop-button` overlay DOM. This is explicit LLM-agent-browser fingerprinting, not generic bot heuristics.
- **`webgl`** (18 + `UNMASKED_*`), canvas/`toDataURL` (incl. font metrics), screen, `hardwareConcurrency`, `deviceMemory`, plugins, mouse/touch/keyboard, performance, `btoa`/`atob` + XOR (`encrypt:3`).
- **`wgp`** — `navigator.gpu.requestAdapter()` with `limits`/`info` reads.
- **`jsm`** — `getHighEntropyValues` / `userAgentData` UA-CH pull, plus `navigator.storage.estimate()`.
- **`stm`** — `speechSynthesis.getVoices()` on `voiceschanged`, `mediaDevices.enumerateDevices()` + legacy `getSources`.
- **`wrtc`** — full ICE candidate/SDP exfiltrated (`"SDP":"v=0\r\no=- 8313019651235190690 2 IN IP4 127.0.0.1\r\n…"` in `events-ice.json`).
- **`imm`** — behavioral events validated for `isTrusted`.
- **`pow`** — server-issued PoW cost gate (`{"challenge":"GEBme0ihiCI=","num":4096,"v":"2"}`, wire form `"powt":"GEBme0ihiCI=-4096-v2"`), not payload integrity.

**The `T1…T100` battery is an exotic-API census, not just a `Function#toString` check.** `T10` returns `{cdc_override_array, webdriver, e, i, ii}` — a combined ChromeDriver (`cdc_` array) + native-source probe. `T50` adds a `contentWindow` getter native-source check. `T51` is a broad `protos` map covering `sendBeacon`, `vendorSub`, `contentWindow`, `getGamepads`, `getBattery`, `requestMIDIAccess`, `usb`, `xr`, `storageBuckets`, `adAuctionComponents`, `requestMediaKeySystemAccess`/`createSession` (EME/DRM), `decodingInfo` (MediaCapabilities), and more.

**Live matrix:** no live-tamper matrix was run (read-only pass). The Wish `/api/order` token test returned 403 for every `forterToken` variant (auth-gated), so no server-acceptance conclusion was drawn there.

---

## Quirks & Novelties

- **The key that survived re-minification.** The same hardcoded AES-256 key persisted through a full re-minification from the Oct-31 to the Dec-03 build. Any build decrypts any blob. This is the negative lesson of the year: the wire wrapper buys nothing.
- **Staged blobs leak plaintext before encryption.** The sensor creates a page-world `Blob(text/plain; charset=UTF-8)` containing the **plaintext** first, then `Blob(…charset=gzip)`, then encrypts. Hook `Blob` and you read the payload before the AES layer ever runs — a design accident (presumably for debug logging) that leaks to the page.
- **Named AI-agent-browser fingerprinting.** The `opd` action carries a hardcoded brand table (`grokbot`, `perplexity`, `perplexity_comet`, `magnitude`, `skyvern`, `browserUse`, `browserbase`, `director`, `stagehand`) plus `__stagehandInjected` and `[id^="pplx-agent-"]` DOM probes. Forter is one of the few sensors that fingerprints LLM-agent browsers *by name*.
- **Cross-realm execution harness.** A blob `Worker` (execution timing, terminated after) plus a `srcdoc` iframe running `createObjectURL('application/javascript')` that defines `self.md5` — a sandboxed MD5/worker timing rig, not just a `workerExecTime` number.
- **Active anti-debug layer.** A `debugger;` canary tested via regex-escaped `Function#toString`, plus an `Error.prepareStackTrace` hook to detect stack-trace tampering. The "cheap obfuscation, not a VM" verdict holds — but there's a real anti-debug layer underneath.
- **`T99` — the standout trap.** It hooks `media.canPlayType` inside a MediaCapabilities/EME cluster (`mediaCapabilities`, `decodingInfo`, `requestMediaKeySystemAccess`, `createSession`) and inverts the semantic: the trap fires when you *honour the callback*. Any hook that respects the callback hands Forter a clean "I'm hooked" signal without ever comparing strings → `isPS:true` (patched).
- **`MutationObserver` trap.** Detects a missing/patched `MutationObserver` and reports `"observer is not available"` with a stack.
- **PoW cost gate on beacon issuance.** A server-issued `pow`/`powt` challenge (`num=4096`) separates "can I send a beacon at all" from "does the server trust the beacon" — genuinely unusual in the fraud-sensor space.
- **Control-flow flattening + string encoding** (`for(;i1r!==9;){switch(i1r){case 5:…}}`) — switch-flattened, **not** a VM. Cheap obfuscation, same class as SEON/Castle.
- **Companion endpoints are plaintext** (`wpt.json`, `prop.json`), giving a clean format map even before key recovery.

---

## Strengths, Weaknesses & Builder Takeaway

**Copy:**
- A lightweight, server-issued PoW challenge as a beacon-emission throttle.
- A native-source canary on a handful of accessors you actually rely on — pick ones the target automation *must* tamper with (`navigator.webdriver`, `navigator.userAgentData`, `screen.availWidth`, `hardwareConcurrency`) and log the *hint* of tampering (e.g., any `{` in a getter's source). Don't ship all of Forter's battery — it's readable and expensive.
- The `T99` inversion trick: fire the trap when a hook *honours* the callback, catching careful hooks that never compare strings.
- Named AI-agent-browser detection: a small brand table + a couple of DOM markers (`__stagehandInjected`, agent-overlay selectors) is cheap and catches a class of traffic generic bot heuristics miss.

**Avoid:**
- Shipping a static AES key in the client with no MAC over the plaintext. One captured blob = full plaintext for every visitor to that build.
- No per-request random IV, no asymmetric wrapping for the events channel.
- No MAC or signature over the plaintext — the round-trip re-encrypts to a structurally identical envelope, so the server can't distinguish a forged beacon from a genuine one by format alone.
- Treating `pow` as integrity — it's a cost gate, and nothing binds the sealed blob to the challenge.
- If you need the client to seal, derive from a per-session ECDH handshake *and* MAC the plaintext with a server-visible commitment (see Keyring — noting even Keyring's version needs a server-side binding to be sound). Or just do `JSON → gzip → base64` and let the wire be readable; trust the server-issued token, not the wire wrapper. Forter's architecture would be no less secure and far simpler if the AES layer were deleted entirely.

---

## Demo, Artifacts & Files

**Watch the capture** (terminal capture of `scripts/demo-forter.py` printing the complete decrypted `/events` payload — wire 5,808 B → AES-CTR → gzip → full JSON, 19 signals, no truncation):

<img src="assets/videos/full-payload-demo.gif" width="720" alt="Forter full payload demo" />

<video controls preload="metadata" width="720"><source src="assets/videos/full-payload-demo.mp4" type="video/mp4"></video>

Reproduce it yourself:

```bash
python3 scripts/demo-forter.py artifacts/decrypted/events-full.json
```

The full plaintext JSON is also at [artifacts/decrypted/events-full.json](artifacts/decrypted/events-full.json) (24,556 B).
[Download the mp4](https://raw.githubusercontent.com/JWally/dfp-redteam-forter/main/assets/videos/full-payload-demo.mp4)

### The decrypt/tamper harness

`scripts/ftr-decrypt.py` — decrypt a captured `/events` blob, dump the JSON, modify a signal, re-encrypt, and show the round-trip:

```bash
python3 scripts/ftr-decrypt.py <captured-blob.bin>
```

### Recorded run — plaintext + tamper round-trip (2026-11-01)

```
decrypted JSON keys: ['user', 'bcn', 'si', 'powt', 'userId', 'userAgent', 'url', 'refer']
  bcn: 10913773-011f-43f0-b867-d1857d93e8ce | si: 9b7afadc4f9b | userId: b1382e45317640ad8042a326de331dc3
  actions: ['language', 'time', 'browser', 'plugins', 'load', 'cfp', 'hdls', 'ipfi', 'mcon', 'opd', 'rndrtl', 'scr', 'wgp', 'jsm', 'stm', 'webgl', 'wrtc', 'imm', 'pow']

TAMPERED: webgl.mtHardwareConcurrency 12 -> 2, UA -> Chrome/999

round-trip:
  orig wire len: 5808 | new wire len: 5793
  orig head: a1426501bff79575 | new head: a1426501a364721f
  re-decrypt new wire head: b'{"user":'

  -> structurally identical envelope; server can't tell it from a genuine beacon by format.
```

**Proof:** the captured wire blob decrypts to full readable JSON (canvas/webgl/UA/network signals), and a tampered copy re-encrypts to a structurally identical envelope — the transport provides zero integrity because **the key ships in the client**. Captured blobs + decrypted outputs in `artifacts/decrypted/`.

### Files

- `scripts/ftr-decrypt.py` — decrypt + tamper harness
- `scripts/ftr-raw2.mjs` — captures the wire blob as raw bytes (sendBeacon hook)
- `scripts/ftr-subtle.mjs` — hooks `crypto.subtle` to confirm the static key
- `scripts/ftr-*.mjs` — capture probes (flow, events, blob-hook)
- `artifacts/decrypted/` — decrypted payloads (full, ice, tampered)
- `artifacts/forter-payload.json` — the encrypted `/events` Blob bodies
- `artifacts/forter-token.json` — decoded `forterToken`
- `artifacts/events-capture.json` — wpt/config POSTs
- `artifacts/forter-sensor.js` — the 593 KB sensor (from cdn4)
- writeups: `FORTER_SENSOR_PASS_2026_10_31.md` (first pass), `FORTER_DECRYPT_2026_11_01.md` (the decrypt)

### Honest caveats

- We did **not** ship the tampered blob to a live endpoint (read-only pass); the round-trip is proven locally. Whether the server *accepts* tampered signals for scoring is untested — but the transport layer provides zero protection: the key ships in the client.
- The `pow`/`powt` token is a server-issued challenge (`num=4096` PoW); not minted. It's a cost gate on beacon issuance, not payload integrity.
- Beacons were captured at the `sendBeacon` boundary (the only place the body is visible). No account data touched.
