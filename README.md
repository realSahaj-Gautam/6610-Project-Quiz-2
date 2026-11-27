# Sigma to Forensic Lucid Encoder

**INSE 6610 — Fall 2026 | Concordia University**

## Overview

This academic project aims to develop an encoder that translates Sigma detection rules into Forensic Lucid transition functions for formal digital forensic reasoning and event reconstruction. The project explores conventional parser-based translation and AI-assisted translation, using IPv6 Stateless Address Autoconfiguration (SLAAC) network evidence as an example. Reverse translation is an optional future extension.

## Objectives

- Parse Sigma YAML detection rules and preserve their logical conditions.
- Define a common intermediate representation for communication between the parser and generator.
- Generate Forensic Lucid specifications and transition functions.
- Compare conventional and AI-assisted translation approaches.
- Validate generated specifications for syntax and semantic correctness.
- Document reproducible experiments, errors and limitations.

## Proposed architecture

```mermaid
flowchart TD
    A[Sigma YAML rule] --> B[Conventional parser]
    A --> C[AI-assisted translator]
    B --> D[JSON condition tree]
    D --> E[Forensic Lucid generator]
    E --> F[Generated specification]
    C --> F
    G[PCAP and IPL evidence] --> H[Evidence and event mapping]
    H --> I[Validation and evaluation]
    F --> I
    J[Python reference state machine] --> I
```

The architecture is a proposed design; the complete encoder and AI integration are not verified by the current prototype.

## Example dataset

The intended example is a FreeBSD 9.0 SLAAC startup capture and its corresponding Forensic Lucid representation:

| Evidence | Purpose |
|---|---|
| `slaac-freebsd-9_0.pcap` | Raw IPv6 network traffic |
| `slaac-freebsd-9_0.ipl` | Structured forensic observations |

The original dataset files are not included in the current validation package. Obtain them from the authorized course/project source before attempting evidence-based replay, and record their provenance and hashes. The existing IPL representation reportedly omits IPv6 addresses and ICMPv6 types; additional event extraction may be necessary.

## Current prototype

The Q7(c) prototype models the configuration status of a single IPv6 address. It uses synthetic events rather than claiming to reconstruct the original capture.

| Current state | Event | Next state |
|---|---|---|
| UNCONFIGURED | ADDRESS_GENERATED | TENTATIVE |
| TENTATIVE | DAD_NS | TENTATIVE |
| TENTATIVE | DAD_SUCCESS | PREFERRED |
| TENTATIVE | DAD_CONFLICT | DUPLICATE |

This simplified model assumes DAD is enabled and a positive preferred lifetime for successful configuration. An incomplete capture does not establish successful DAD completion.

## Repository structure

Suggested layout when uploading the existing validation package:

```text
Sigma-to-Forensic-Lucid/
├── README.md
└── Q7c/
    ├── 01_model.md
    ├── 02_prompts.md
    ├── 03_formalization.md
    ├── 04_validation.md
    ├── slaac_attempt.ipl
    ├── replay.py
    ├── test_replay.py
    └── test_results.txt
```

## Getting started

Requirements: Python 3 (standard library only for the reference model). A compatible Forensic Lucid compiler is required for separate IPL validation.

After cloning or downloading the repository, open a terminal in its root and run:

```powershell
cd Q7c
python -m py_compile replay.py test_replay.py
python -m unittest -v
```

Example of running the reference model:

```powershell
python -c "from replay import replay; print(replay(['ADDRESS_GENERATED', 'DAD_NS', 'DAD_SUCCESS']).value)"
```

Expected output: `PREFERRED`.

## Validation status

| Validation | Status |
|---|---|
| Python syntax | Passed |
| Synthetic Python unit tests | 9/9 passed |
| Forensic Lucid syntax and semantics | Pending compiler validation |
| Original PCAP/IPL reconstruction | Pending evidence acquisition and event mapping |
| End-to-end Sigma encoder and AI comparison | Planned / not verified by this prototype |

The Python test suite covers successful configuration, conflicts, incomplete and empty event sequences, repeated solicitations, invalid event ordering, unknown events and backward reconstruction. The test pass rate does not measure Forensic Lucid correctness or real-world detection accuracy.

## Team responsibilities

| Team member | Responsibility |
|---|---|
| Ishav | Sigma parsing, field mapping and AI input processing |
| Meet | Forensic Lucid generation, evidence representation and output validation |
| Sahaj Gautam | Integration, testing, CLI development, evaluation and documentation |

## References

- [SigmaHQ rules and specification resources](https://github.com/SigmaHQ/sigma)
- Mokhov, S. A. (2013). [Intensional Cyberforensics](https://arxiv.org/abs/1312.0466). PhD thesis, Concordia University.
- Gladyshev, P., and Patel, A. *Finite state machine approach to digital event reconstruction*.
- Gladyshev, P. (2005). *Finite state machine analysis of a blackmail investigation*.
- [RFC 4862 — IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862)
- [Python unittest documentation](https://docs.python.org/3/library/unittest.html)

## AI assistance and academic use

ChatGPT assisted with state-machine modelling, preliminary Forensic Lucid formalization, Python reference code and testing documentation. Prompt records and validation limitations are included in the supporting files. This repository is intended for academic research and educational use. No software license has been selected in this README.
