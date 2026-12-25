# Mohamed Walid Abd Alrzaak Hassen

Independent open-source software and security developer (Norway / Tbilisi). I build deterministic, auditable, zero-dependency tools for AI control, model supply-chain security, HTTP upload sanitization, autonomous-agent spend guardrails, and European compliance formats.

- **Email:** `mohamedwhassen@gmail.com`
- **License Default:** MIT
- **Engineering Principle:** Read the primary binary/protocol specification, keep runtime dependencies at zero wherever practical, fail closed on malformed input, and ship reproducible tests and demos anyone can verify locally in ten seconds.

---

## Public Open-Source Repositories

| Repository | Version | Runtime Dependencies | Automated Tests | What It Does |
|---|---|---|---|---|
| **[`agentgate-mcp`](https://github.com/mohamedwhassen/agentgate-mcp)** | `v0.1.0` | Pure Python 3.10+ stdlib (zero runtime deps) | `65` passing | Pre-execution AI Control MCP/shell interceptor: binary container/metadata & covert-channel inspection, `PyRigor` static Python AST test-integrity gate, asymmetric Prosecutor-Judge loop with hard policy floors, SHA-256 audit log, and 16-scenario `ControlLeak` red-team suite. |
| **[`cleanframe-edge`](https://github.com/mohamedwhassen/cleanframe-edge)** | `v0.1.0` | Pure Python 3.10+ stdlib (zero runtime deps) | `88` passing | Sub-5 ms inline HTTP reverse-proxy sanitizer (behind NGINX/Caddy) for JPEG, PNG, and PDF uploads: strips EXIF/XMP, PDF incremental revision drafts, review annotations, active scripts, and polyglot trailers while preserving WCAG 2.1 / PDF-UA vector text and enforcing Dutch BSN (11-proef) and NL IBAN guardrails. |
| **[`mlaudit-oss`](https://github.com/mohamedwhassen/mlaudit-oss)** | `v0.1.0` | Pure Python 3.10+ stdlib (zero runtime deps) | `126` passing | Static supply-chain security scanner for serialized AI/ML model files: Pickle (protocols 0-5 via `pickletools.genops`, never calling `pickle.loads`), SafeTensors, GGUF (`chat_template` Jinja2 SSTI), ONNX (`external_data` protobuf traversal), and PyTorch ZIP archives, with SARIF 2.1.0 CI output. |
| **[`x402-guard`](https://github.com/mohamedwhassen/x402-guard)** | `v0.1.0` | Pure Python 3.10+ stdlib (zero runtime deps) | `71` passing | HTTP `402 Payment Required` autonomous AI-agent spend firewall and circuit breaker: exact `Decimal` spend caps, EVM/EIP-55 and Stellar StrKey (`G...` CRC16-XModem) validation, `X-Base-Builder-Code` attribution, prompt-injection challenge defense, nonce replay blocking, and SHA-256 hash-chained audit ledger. |
| **[`opensaft-no`](https://github.com/mohamedwhassen/opensaft-no)** | `v0.3.2` | Pure Python stdlib (zero runtime deps) | Verified CLI | Deterministic Norwegian SAF-T Financial v1.30 XML generator, NS 4102 (*Norsk Standard Kontoplan*) double-entry validator, and 25% MVA DDP import customs calculator. |
| **[`cleanframe-oss`](https://github.com/mohamedwhassen/cleanframe-oss)** | `v0.4.2` | Python + `FFmpeg` CLI (offline local execution) | Verified CLI | Client-side offline video/media metadata sanitizer: strips mobile QuickTime/MP4 container atoms and encoder signatures via `FFmpeg`, applies calibrated 64-bit `pHash`/`dHash` perturbations, and writes local SHA-256 chain-of-custody manifests. |

---

## Quick Local Verification

Every core security repository includes a self-contained runnable demonstration that requires zero external API keys:

```bash
# AI Control MCP/shell interceptor + ControlLeak red-team suite
python3 -m agentgate_mcp demo

# Inline HTTP edge sanitizer + strict Dutch Woo BSN/IBAN gate
python3 -m cleanframe_edge demo

# Static AI/ML supply-chain security scanner (Pickle, SafeTensors, GGUF, ONNX, PyTorch ZIP)
python3 -m mlaudit demo

# HTTP 402 autonomous-agent spend firewall + SHA-256 ledger verification
python3 -m x402_guard demo
```

All projects are released under the canonical [MIT License](https://opensource.org/licenses/MIT).
