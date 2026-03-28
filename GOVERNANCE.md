# Governance

This document describes the governance model for the UMAO Specification project.

## 1. Roles

### 1.1 Maintainers

Maintainers are responsible for the overall direction of the specification, reviewing contributions, and approving changes to normative content. Maintainers are listed in `CONTRIBUTORS.md`.

Maintainer responsibilities:
- Review and merge pull requests to specification documents
- Ensure normative language consistency (RFC 2119 compliance)
- Manage specification versioning and release process
- Resolve disputes through consensus-seeking discussion

### 1.2 Contributors

Any individual or organization that submits a pull request to the specification repository is a Contributor, subject to the Community Specification License 1.0.

### 1.3 Implementers

Organizations or individuals building implementations of the UMAO Specification. Implementers are encouraged to sign off in `NOTICES.md` and participate in conformance testing.

## 2. Decision Process

### 2.1 Consensus

Decisions are made by consensus among Maintainers. Consensus means no Maintainer has raised a sustained objection after reasonable discussion.

### 2.2 Voting

If consensus cannot be reached, decisions require approval from a simple majority of Maintainers. Each Maintainer organization has one vote.

### 2.3 Appeals

Decisions may be appealed by any Contributor. Appeals are resolved through Maintainer discussion and, if necessary, a vote.

## 3. Contribution Process

1. Open an issue describing the proposed change
2. Submit a pull request referencing the issue
3. Maintainers review for technical correctness and normative language compliance
4. Changes to normative content require approval from at least two Maintainers
5. Changes to non-normative content (primer, examples) require one Maintainer approval

## 4. Specification Versioning

### 4.1 Community Preview Specifications

All specifications begin as Community Preview. Preview versions use the format `1.0.0-preview.1`, `1.0.0-preview.2`, etc.

### 4.2 Approved Specifications

A Community Preview specification becomes an Approved Specification when:
- All Maintainers have reviewed the final preview
- No unresolved objections remain
- Conformance test fixtures pass against the specification
- A formal approval vote passes by consensus or majority

### 4.3 Version Numbering

- **Major versions** (2.0.0, 3.0.0): Breaking changes to normative content
- **Minor versions** (1.1.0, 1.2.0): Backwards-compatible additions to normative content
- **Patch versions** (1.0.1): Errata, clarifications, non-normative updates
- **Preview versions** (1.0.0-preview.N): Pre-approval iterations during Community Preview

## 5. Intellectual Property

All contributions are subject to the Community Specification License 1.0 as described in `LICENSE.md`. Patent exclusion notices must be filed within 45 days per Section 3 of the License.
