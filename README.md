# AGID Postal Country Pack Template

Template for Postal Forge packs. It supports countries with reliable postal codes, weak postal APIs, no postal code systems, and AGID-primary regions.

## Postal modes

- `postal-code-available-reliable-api`: auto-fill and strong validation.
- `postal-code-available-weak-api`: format validation, candidates, manual-first.
- `no-postal-code-strong-geo-oss`: AGID/coordinate/admin/place verified.
- `no-postal-code-weak-geo-oss`: AGID and manual review required.
