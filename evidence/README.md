# Evidence

This folder is where I put proof from my own lab. Nothing in this folder yet is a finding. I do not add a screenshot until it comes from a test I ran.

Screenshot pending: all 15 files in [docs/screenshot-checklist.md](../docs/screenshot-checklist.md).

## Redact before I commit

Screenshots and exports often contain identifiers I should not publish.

I remove or cover all of the following before a file goes into git:

- Public and private IP addresses
- Tenant IDs and subscription IDs
- Workspace IDs and agent IDs
- Email addresses and user principal names
- Passwords, tokens, keys and connection strings
- Names of people that are not me, and any data from a real organisation

A lab username I created, such as `labguess`, can stay if it identifies the test. When I am unsure, I cover it.

I do not commit memory dumps, registry hive copies, packet captures or raw `.evtx` files. Those can contain passwords and other secrets. `.gitignore` ignores `evidence/raw/`, `evidence/unredacted/`, `*.dmp`, `*.evtx` and `*.pcap` for that reason.

The Defender onboarding package contains an organisation id. I keep it on the lab VM and I do not put it in this repo.

## File names

I use the names in [docs/screenshot-checklist.md](../docs/screenshot-checklist.md). Example: `evidence/01-sentinel-workspace.png`.

Deleting a secret from git history is harder than deleting the file before the first commit. I check the image at full size before I add it.

## Empty is a valid result

A query that returns no rows is still evidence, if the screenshot shows the query text, the time range and the empty grid. I write that outcome in the report. I do not edit the image to add a row.
