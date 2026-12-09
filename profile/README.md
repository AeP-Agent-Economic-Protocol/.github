![AeP Labs](banner.png)

# AeP Labs — AeP Sentinel

**Identity is not authorization.**

AeP Labs builds the assurance layer for autonomous AI agents: containment, attestation, and underwriting. Sentinel mediates what an agent is allowed to do, verifies the environment it runs in, and produces signed evidence of what happened.

---

## How Sentinel Works

Sentinel holds each agent's signing key (ECDSA P-256/P-384, Ed25519) inside isolated hardware, a cloud Trusted Execution Environment or an edge device, and evaluates cumulative behavior over time in deterministic 128-bit I64F64 fixed-point arithmetic before signing any action.

- **Unexported hardware signing key:** generated inside volatile enclave memory and never exported; relying APIs pin the attested public key. A compromised host OS can deny, delay, or reorder calls, but cannot inspect volatile memory, extract the key, or obtain out-of-policy signatures.
- **Catches slow, multi-step drains:** static signers enforcing single-call caps and static allowlists approve 49 consecutive $4,800 transfers ($235,200 drained) under a $5,000 single-call limit. Sentinel evaluates stateful sequential drift (OU + GARCH(1,1) + Page's CUSUM) over RFC 8785 canonicalized payloads and returns one of five rulings: ALLOW, MODIFY, STEP_UP, DEFER, DENY. No second-AI judges and no model weights required.
- **Evidence on denial:** on DENY, authority is latched and mediated signing halts. The system emits a fresh-nonce-bound Proof of Physical Consequence (PoPC) state-delta receipt and commits to a tamper-evident RFC 6962 (SHA-256 / SHA-384 / SHA3-256) audit trail without storing raw prompts.

---

## Hardware and Trust Boundaries

Verified live:

| Platform | Hardware Target | Trust Boundary |
| --- | --- | --- |
| **AWS Nitro Enclaves** | c6i.xlarge / c7i.16xlarge | Isolates volatile key custody from the parent EC2 OS (trusts the AWS Nitro hypervisor). |
| **AMD EPYC SEV-SNP** | AWS SEV-SNP · Azure Standard_DC4as_v5 · GCP N2D | Hardware-encrypted Confidential VM memory protecting against a hostile cloud hypervisor. |

Targets, fail-closed until verified:

| Platform | Status |
| --- | --- |
| **NVIDIA Hopper / Blackwell Confidential Computing** | Attestation path in development (SPDM 1.2); not a verified platform. |
| **Intel TDX** | Fails closed; not implemented. |
| **Edge physical interlock (RP2350)** | Bench target for the hardware power-cut path; not yet built. |

---

## Measured Baselines (TRL 4)

- **Deterministic 128-bit I64F64 math (10^7 steps vs. 106-bit Dekker/Knuth double-double):** 2.93 × 10⁻¹⁷ max OU error, 2.04 × 10⁻¹⁹ max exogenous GARCH(1,1) error, 4.76 × 10⁻¹⁵ max endogenous GARCH(1,1) error.
- **Software stream severance (measured, local OS loopback TCP):** 0.62 ms p99 (0.4768 ms p50) across 24 adversarial streams with 0/12 false halts across concurrent benign streams (1.73 ms p99 with synchronous disk PoPC persistence; simulation=true, outside a hardware TEE).
- **Timing assurance:** 9 user-space dudect timing suites (20,000 samples/class, CI gate |t| < 10; no detected timing leakage).
- **Prospective Phase I evaluation:** bare-metal SEV-SNP benchmarking and adaptive sleeper-agent evaluations are scoped for prospective Phase I independent testing with George Mason University (SECSAT Lab). AeP Labs holds an executed Sponsored Research Agreement with George Mason University (SECSAT Lab), effective April 2026 to April 2028, with zero background-IP ownership, code authorship, or license granted to GMU.

---

## 3-Tier Open-Core Architecture

| Tier | License | Functional Scope |
| --- | --- | --- |
| **Tier 1: Developer Commons & Verifiers** | **Apache-2.0** | Client SDKs, RFC 8785 JCS canonicalization helpers, Envoy/MCP gateway policy filters, and standalone multi-cloud hardware quote & PoPC receipt verifiers (Apache-2.0 § 3 grants zero implied patent license to Tier 2 or Tier 3 runtimes). |
| **Tier 2: Protocol Core & Risk Engine** | **BUSL-1.1** (source-available) | zero-std / bare-metal deterministic fixed-point sequential behavioral risk kernel (OU + GARCH(1,1) + Page's CUSUM), hardware TEE quote & attestation drivers, tamper-evident Merkle PoPC audit journal, streaming containment server, and formal/timing verification suites. |
| **Tier 3: Enterprise Platform & Hardware Interlock** | **Proprietary Commercial** | Production Confidential VM enclave custodian runtime (holding unexported volatile signing keys), bare-metal RP2350 physical power interlock firmware, PoPC compliance/insurability packs, and enterprise SLAs. Commercial licensing; terms on request. |

> **Visibility:** Code repositories in this organization are currently private. Public release is staged and will be announced here.

---

## Canonical Resources (aep-labs.com)

- **System Overview & Interactive Architecture**: Plain-English overview, 3-step containment stage, 10-line gateway/SDK setup, and honest threat limits. https://aep-labs.com
- **Interactive Browser Verifier**: Live in-browser tests for RFC 8785 duplicate-key tampering, genuine AWS Nitro COSE_Sign1 receipts, tamper-evident audit logs, and RP2350 power cutoff proofs.
- **Speed & Proof Benchmarks**: Disaggregated TRL 4 measurements vs. Phase I targets.
- **Research & Prospective Phase I Agenda**: AeP Sentinel open research agenda and prospective Phase I GMU SECSAT Lab evaluation scope.
- **Government Capability Statement**: Printable 1-page federal brief (CAGE 1A8N0 · UEI Q4AXQU1JK7A7 · NAICS 541715).
- **Security Disclosure Policy**: RFC 9116 manifest (/.well-known/security.txt), 3-step metadata-first encrypted handshake, and good-faith safe harbor (zero implied patent license).

---

**AeP Labs** · Bradenton, FL · SAM.gov UEI Q4AXQU1JK7A7 · CAGE 1A8N0 · Contact: stephen@aep-labs.com

Sole Inventor & Code Author: Stephen D. Smith · U.S. Nonprovisional Application No. 19/920,978, filed December 8, 2026, claiming benefit of six U.S. provisional applications (USPTO Customer #225171) · Member, NIST AI Consortium (CRADA CN-26-0185, executed November 2026)
