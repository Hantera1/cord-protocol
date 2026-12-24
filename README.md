<p align="center">
  <img src="logo.png.PNG" alt="Cord Logo" width="400">
</p>

# CORD

**An open protocol by Hantera · Created by KentPH**

Cord is an open, vendor-neutral protocol draft for creating and independently verifying cryptographic evidence about AI events.

## What Core v0.1 does

Cord Core uses a `bundle.json` and a `receipt.json`. The verifier checks the bundle schema, canonical bundle hash, and exact bundle-file hash. Verification is offline.

A PASS means the supplied bundle is valid under the supported Core version and its hashes match the supplied receipt. It does **not** prove who created the files, that the declared AI model generated the output, or that the timestamp is trusted. An attacker who can replace both files can create a new matching pair. See the [Security Model](docs/SECURITY-MODEL.md).

> **Status: Experimental draft (v0.1).** Do not use as a production security certification. The specification and reference implementation are being developed and need independent review.

## Quick start

Python 3.10 or later for Core; the optional signature and Trust Store extensions require the dependencies in `requirements.txt`.

Create a receipt for a valid bundle:

```bash
python verifier/verify.py create bundle.json receipt.json --created-at 2026-03-06T12:00:05Z
```

Verify the evidence package:

```bash
python verifier/verify.py verify bundle.json receipt.json
```

The verifier prints JSON. It exits with code `0` on success and `1` on invalid input or a failed check.

Run the automated tests:

```bash
python -m unittest discover -s tests -v
```

Try the fixed test vector:

```bash
python verifier/verify.py verify test-vectors/bundle_valid.json test-vectors/receipt_valid.json
```

## Core formats

- [Cord Core Formats v0.1](spec/FORMATS.md)
- [Project Charter](docs/PROJECT-CHARTER.md)
- [Completion Roadmap](docs/ROADMAP.md)
- [Security Model](docs/SECURITY-MODEL.md)
- [Luxury Asset Verification Profile (proposed)](spec/LUXURY-ASSET-VERIFICATION.md)
- [Application Portfolio and Reserved Use Cases](spec/APPLICATION-PORTFOLIO.md)
- [Clock Verification Profile (proposed)](spec/CLOCK-VERIFICATION.md)
- [Application Profile Manifest and Verification Model (proposed)](spec/PROFILE-MANIFEST.md)
- [Profile Manifest JSON Schema 0.1](schemas/profile-manifest-0.1.schema.json)
- [Contributing](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)

## Design principles

- Open and implementation-neutral.
- Offline verification; no Cord account or server required.
- Strict schemas and deterministic test vectors.
- Vendor-neutral integrations.
- Signatures and trusted timestamps are separate future extensions, not implied by Core PASS.

## Contributing

We welcome protocol reviews, independent implementations, verifier improvements, test vectors, SDKs, and integration examples. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue before proposing significant protocol changes.

## Support

Voluntary donations support development and do not buy protocol privileges or influence verification results.

**Ethereum (ETH)**

`0x3d6344fc57ba0039429bdf78dd7ca734c42195b9`

**Bitcoin (BTC)**

`bc1q8qtrmfmq53smfhzp8s6p9er080z66zvzae9f38`

## License

Cord is published under the [Apache License 2.0](LICENSE).

## Origin and attribution

**CORD by Hantera — Created by KentPH.**

Cord was initiated by Hantera and KentPH. The protocol is open for everyone to inspect, implement, use, and extend under the project license. Independent implementations and community contributions are welcome.

Project creator: [KentPH / Hantera](https://github.com/Hantera1).


## Independent Core implementations

- Python reference verifier: `verifier/verify.py`
- Dependency-free JavaScript verifier: `sdk/javascript/src/core.mjs`

Run both conformance suites:

```bash
python -m unittest discover -s tests -v
node --test sdk/javascript/test/core.test.mjs
```

Both implementations verify the published Core v0.1 test vector and share
strict parsing, canonicalization, hash, and malformed-input expectations.
The JavaScript receipt creator reproduces the published receipt fixture
byte-for-byte. Passing these tests demonstrates agreement for the published
vectors and covered cases; it is not a complete independent security audit.

## Python integration

A minimal helper is available at `sdk/python/cord_sdk.py`; see
`examples/python_quickstart.py`. Install the signing dependency with
`python -m pip install -r requirements.txt`. The signed-receipt and
event-chain extensions are experimental. A chain requires an externally
retained checkpoint to detect full-chain replacement.

## Experimental extensions

- [Ed25519 signed receipt](spec/SIGNED-RECEIPT.md)
- [Offline Trust Store v0.1](spec/TRUST-STORE.md)
- [RFC 3161 Trusted Timestamp Profile (experimental)](spec/RFC3161-TIMESTAMP.md)
- [Trust Store JSON Schema](schemas/trust-store-0.1.schema.json)
- [Receipt event chain](spec/EVENT-CHAIN.md)

### Verify a signed receipt with a pinned trust store

The trust-store resolver is an experimental Python extension. Its SHA-256 pin
must come from trusted local configuration, not from the evidence package.

```python
import json
import os
from verifier.trust_store import (
    load_signed_receipt_inputs,
    load_trust_store,
    verify_signed_receipt_with_store,
)

# Obtain this digest through an independently trusted configuration channel.
trust_store = load_trust_store(
    "trust-store.json",
    expected_sha256=os.environ["CORD_TRUST_STORE_SHA256"],
)

receipt, envelope = load_signed_receipt_inputs(
    "receipt.json",
    "receipt.signature.json",
)

result = verify_signed_receipt_with_store(
    receipt,
    envelope,
    trust_store,
    required_role="manufacturer",
    # Keep None unless a separate trusted-time validator has validated the source.
    trusted_signature_time=None,
)
print(json.dumps(result, indent=2))
```

Without independently validated trusted signing time, historical key validity
is reported as `INDETERMINATE`; the producer-declared `receipt.created_at`
is never treated as trusted signing time. The resolver does not validate RFC
3161 tokens, establish civil identity, or prove the truth of signed claims.

Core remains independent of these extensions. The extensions do not make CORD
a production security certification.

## RFC 3161 trusted timestamp verification (experimental)

The experimental timestamp verifier validates an RFC 3161 DER/CMS token whose message imprint covers the exact raw 64-byte Ed25519 signature from a CORD Signed Receipt v0.1 envelope. It validates the TSA chain at the signed generation time and enforces the timestamping certificate purpose. SHA-256, SHA-384, and SHA-512 message-imprint algorithms are accepted.

Example: load a locally pinned Trust Store, parse the receipt and detached envelope, then validate the TSA token and apply signer-key policy:

```python
import os
from pathlib import Path

from verifier.trust_store import load_trust_store, load_signed_receipt_inputs
from verifier.trusted_timestamp import verify_signed_receipt_with_timestamp

trust_store = load_trust_store(
    "trust-store.json",
    expected_sha256=os.environ["CORD_TRUST_STORE_SHA256"],
)
receipt, envelope = load_signed_receipt_inputs("receipt.json", "signature.json")

result = verify_signed_receipt_with_timestamp(
    receipt,
    envelope,
    trust_store,
    Path("timestamp.tsr").read_bytes(),
    tsa_ca_file="tsa-ca.pem",
    required_role="manufacturer",
    crl_file="tsa-ca.crl",
    require_crl=True,
)
print(result["status"])
```

The TSA CA file, any intermediate certificates, and CRL are verifier-side trust inputs; never accept them solely from the evidence package. The composite result is `INDETERMINATE` when the token and signing-key checks pass but TSA revocation has not been checked. OCSP is not implemented. The profile and Python implementation are experimental and have not undergone independent security audit or third-party interoperability review. See [the RFC 3161 profile](spec/RFC3161-TIMESTAMP.md).

