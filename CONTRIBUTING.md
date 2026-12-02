# Contributing to `agentic-perimeter`

Contributions, bug reports, false-positive reports, and spec-conformance fixes are welcome.

## Project Guardrails

Every change must preserve four core invariants:

1. **100% Passive Only:** Use only public DNS/DoH queries, public Certificate Transparency logs, passive TLS leaf SAN reads, rate-limited HTTP GET on standard public discovery paths (`/.well-known/*`, `/mcp`), public registry APIs, and read-only in-memory static inspection of public tarballs/wheels. Never add intrusive scanning, credential testing, package execution (`npm install` / `pip install`), or remote MCP `tools/call` invocations.
2. **Zero Runtime Dependencies:** Runtime code under `src/agentic_perimeter/` must stay Python 3.11+ standard library only (`dependencies = []` in `pyproject.toml`).
3. **Neutral, Verifiable Labels:** Describe observable provenance facts (e.g., `unverified`, `third-party hosted proxy`). Never label third-party maintainers or commercial aggregators as "malicious".
4. **Anonymized Public Studies:** Published study datasets and reports must never attach `A–F` grades or sensitive live findings to named companies.

## Local Development & Tests

```bash
uv run --python 3.12 pytest -v
```

Please add or update unit tests under `tests/` for any parser, scoring, policy, or report change, and keep the entire test suite green.

## Reporting False Positives & Security Issues

- **False positives:** Open an issue using the [False Positive report template](.github/ISSUE_TEMPLATE/false_positive.yml).
- **Live security issues:** Never post sensitive live misconfigurations in public issues. Follow [SECURITY.md](SECURITY.md) and open a private GitHub security advisory.

## External Submissions & Conflict-of-Interest (COI) Disclosure

Whenever `agentic-perimeter` is submitted to an external directory, awesome list, standards working group, or OWASP repository, the pull request or submission **must** include an explicit COI disclosure line:

```text
author/maintainer of agentic-perimeter (COI disclosed)
```
