# Research Timestamp Commitments

This repository stores immutable, public SHA-256 cryptographic commitments proving the existence and exact byte-for-byte integrity of unpublished research code freezes at specific points in time—without disclosing source code, manuscripts, titles, or technical details before publication.

## Protocol (Commit-and-Reveal)

1. When a research snapshot is frozen, a deterministic `FREEZE_MANIFEST.sha256` covering every tracked file is committed and tagged in a private repository.
2. Only opaque cryptographic digests (Git commit SHA-1, Git tree SHA-1, reproducible `git archive` tarball SHA-256, manifest SHA-256, and individual artifact SHA-256 digests) are published here.
3. GitHub's commit history provides an independently verifiable public timestamp for each commitment file under `commitments/`.
4. When the frozen repository or artifacts are later shared with reviewers or released publicly, anyone can verify that not a single byte was altered after the commitment date.

## Verification

Given access to the frozen repository at the recorded tag (`v1.0-review-freeze`):

```sh
# 1. Verify Git commit and tree object IDs match the commitment JSON
git rev-parse 'v1.0-review-freeze^{commit}'
git rev-parse 'v1.0-review-freeze^{tree}'

# 2. Verify reproducible archive SHA-256 matches git_archive_tar_sha256
git archive --format=tar v1.0-review-freeze | shasum -a 256

# 3. Verify the tracked-file manifest hash and every file listed inside it
shasum -a 256 FREEZE_MANIFEST.sha256
shasum -a 256 -c FREEZE_MANIFEST.sha256
```

Each individual file digest in `commitments/*.sha256` can be checked directly with `shasum -a 256 <file>` against its corresponding opaque label.

## Commitments

- [`commitments/2026-12-22-freeze-01.json`](commitments/2026-12-22-freeze-01.json)
- [`commitments/2026-12-22-freeze-01.sha256`](commitments/2026-12-22-freeze-01.sha256)
- [`commitments/2026-12-23-freeze-01.json`](commitments/2026-12-23-freeze-01.json)
- [`commitments/2026-12-23-freeze-01.sha256`](commitments/2026-12-23-freeze-01.sha256)
