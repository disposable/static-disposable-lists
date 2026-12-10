# Agent and contributor notes

## Dynamic domain pools are out of scope

Do NOT add domains that belong to a provider's dynamic or rotating domain pool
to the static lists in this repository (`manual.txt`, `mail-data-hosts-net.txt`).

Rationale: pool membership changes over time. Static entries cannot track that,
so they either go stale (missing new pool domains) or become false positives
when a retired pool domain is later repurposed for legitimate use.

Instead, dynamic providers are handled in the main
[disposable](https://github.com/disposable/disposable) repository:

- File or update an issue there with the `dynamic-domain` label so automated
  collection/crawling can be implemented.
- Existing examples: disposable/disposable#327 (tempmail.fish),
  disposable/disposable#261 (incognitomail), disposable/disposable#331
  (aiemailservice).

A provider's stable primary domain may still be appropriate for `manual.txt`;
the distinction is whether the domain itself is a fixed service domain or a
member of a rotating pool.

## Validation

Data file changes are validated in CI by the `Validate data files` workflow
(`.github/workflows/test-integrity.yml`), which runs JSON schema checks and
`scripts/validate_hostnames.py` over the hostname lists. Run the validator
locally before merging data PRs.
