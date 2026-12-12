# Mycelium: QuantumFlex research prototype

[![License](https://img.shields.io/badge/License-Apache_2.0_|_MIT-blue.svg)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)](https://www.python.org/downloads/)

> **Status:** research prototype, published for study. This is an R&D baseline, **not a security
> release**. The following properties are **not demonstrated** and should not be assumed: ledger
> authentication, end-to-end post-quantum communication, peer hardware attestation, and
> zero-knowledge commitments. Nothing here is offered as production software. The canonical
> cryptographic runtime package (`quantumflex`) is not public. The legacy hand-written FrodoKEM-976
> modules are quarantined and unused.

Mycelium is the public copy of a single-host security and telemetry lab: a crypto-agility daemon,
Open Policy Agent (OPA) policy checks, a C++ evidence engine and signed release provenance. Each
component below is described by what it does and how far it has been checked, nothing more.

My current project is [Deadstop](https://github.com/rahshaun44-byte/deadstop), which grew out of
this lab: it blocks AI agent tool calls your policy doesn't allow, before they run.

---

## Components

- **`pqc-immune-daemon/`**: Python supervisor prototype with a 3-state circuit breaker (`ACTIVE`,
  `QUARANTINE`, `RECOVERY`). It sends a snapshot of the configured algorithm to OPA and, on a
  failing verdict, switches the provider configuration to a fallback.
- **`formal/`**: an F* model of the decision core's state machine (`QuantumFlex_Core.fst`). F*
  checks that model; it says nothing about the rest of the system. A differential harness
  compares the F* model, its KaRaMeL C extraction and a C reference (10,670 checks agreed as of
  2026-11-23). Agreement between implementations is a test result, not a proof.
- **`src/core/` (C++20 evidence engine)**: a single-threaded mTLS IPC server with QFXK framing.
  The framed channel offers an ML-KEM-768 exchange (OpenSSL) with an HMAC-SHA256 confirmation;
  a failed exchange is answered with a reject frame (`0x7F`).
- **`sentinel/policies/`**: OPA Rego policies for algorithm selection and fail-closed isolation.
  Some rules describe attestation inputs; peer hardware attestation is not demonstrated.
- **`tools/qf_audit.py`**: a source-tree inventory tool that lists post-quantum (ML-KEM, ML-DSA)
  and classical primitives and writes a CycloneDX 1.5/1.6 CBOM.

```text
                     Client / Consumer
                             │
                    mutual TLS (OpenSSL)
                             │
                   QFXK Frame Reassembly
              (quantumflex/src/wire/wire_framing.cpp)
                             │
                 IpcServer::handle_framed_message
                    (src/core/ipc_server.cpp)
                             │
              ┌──────────────┴──────────────┐
              │                             │
         0x12 / 0x13                   Anything Else
              │                             │
        MLKem768Engine                 0x7F REJECT
      (OpenSSL ML-KEM-768)        (Fail-Closed Drop)
              │
         0x14 CONFIRM
  HMAC-SHA256(ss, label || ct)
```

---

## Run it

No cloud services are needed.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest -q

opa test pqc-immune-daemon/ -v
opa test sentinel/policies/ -v

python3 tools/qf_audit.py .   # CBOM and OPA verdict in qf-audit-output/
```

---

## Design rules

1. **Fail closed**: a malformed frame, provider failure or missing evidence drops the session or
   quarantines, rather than continuing.
2. **No overstated claims**: no FIPS 140-3 certification, no full-wire post-quantum encryption,
   no quantum immunity, and no "formally verified" beyond the F* model named above.

---

## Community

- **Contributing**: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- **Code of Conduct**: Contributor Covenant v2.1, [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)
- **Security**: report privately as described in [`SECURITY.md`](SECURITY.md), or through
  [GitHub Security Advisories](https://github.com/rahshaun44-byte/mycelium-public/security/advisories/new).
- **License**: Apache-2.0 and MIT. See [`LICENSE`](LICENSE), [`LICENSE-MIT`](LICENSE-MIT) and [`NOTICE`](NOTICE).
