# Contributing to the UMAO Specification

Thank you for your interest in contributing to the UMAO Specification. This document explains how to participate.

## Contributor License Agreement

By submitting a pull request to this repository, you agree to the terms of the [Community Specification License 1.0](LICENSE.md), including patent licensing commitments described therein.

## How to Contribute

### Reporting Issues

- Use GitHub Issues for bug reports, clarification requests, and feature proposals
- Label issues with `normative` for changes to specification documents, or `editorial` for non-normative changes
- Include the specific section reference (e.g., "spec/umao-core.md, Section 3.2")

### Submitting Changes

1. Fork this repository
2. Create a branch from `main` (e.g., `fix/aggregate-contract-typo`)
3. Make your changes following the style guidelines below
4. Ensure examples validate against schemas: run `check-jsonschema` locally
5. Submit a pull request with a clear description of the change and rationale

### Types of Contributions

| Type | Description | Review Required |
|---|---|---|
| **Normative changes** | Modifications to `spec/` documents that change conformance requirements | Two Maintainers |
| **Schema changes** | Modifications to `schemas/` JSON Schema files | Two Maintainers |
| **Editorial changes** | Typos, formatting, clarifications that do not change meaning | One Maintainer |
| **Examples** | New or updated examples in `examples/` | One Maintainer |
| **Primer content** | Changes to `primer/` explanatory documents | One Maintainer |
| **Conformance fixtures** | New test cases in `conformance/` | Two Maintainers |

## Style Guidelines

### Normative Language

All specification documents in `spec/` use [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) normative keywords. When used normatively, these keywords MUST be written in uppercase:

- **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**
- **SHOULD**, **SHOULD NOT**, **RECOMMENDED**
- **MAY**, **OPTIONAL**

### Document Formatting

- Use standard Markdown
- Section numbering follows the pattern: `## 1. Section`, `### 1.1 Subsection`
- JSON examples use 2-space indentation
- Code blocks specify the language (e.g., ` ```json `)
- Cross-references use relative links within the repository

### JSON Schema

- Schemas use JSON Schema draft 2020-12
- Property descriptions are required for all defined properties
- Use `$ref` for shared definitions
- Include `examples` for non-obvious fields

## Code of Conduct

All participants are expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Open a GitHub Discussion for questions about the specification or contribution process.
