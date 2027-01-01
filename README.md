# Carbon

Carbon is the foundation for the Alloy operating system. This repository holds
the project-level guidance for two independently versioned source checkouts:
the Linux kernel and systemd. They are separate Git repositories, not a merged
source tree.

## Repository state

The initial Carbon checkout contained only this README and the existing root
`LICENSE`, on `main` at `ec40012`. It was not a clone of Linux or systemd and
had no project-specific kernel or systemd changes. The root license is retained
as-is; it does not replace either upstream project's license.

## Layout

- `linux/` is the complete Linux `master` commit history with a local `carbon`
  branch; historical blobs are fetched on demand.
- `systemd/` is the full-history systemd checkout, with a local `carbon` branch.
- `docs/` describes upstream tracking, contributions, builds, tests, and
  security updates.
- `patches/linux/` and `patches/systemd/` hold documented Carbon patch series;
  both contain no patches at initialization.

The two source directories are independent Git working trees and are excluded
from the root repository's ordinary file tracking. Keep Carbon-level guidance
and patch records in this repository; commit source changes in the appropriate
project repository.

See [UPSTREAMS.md](docs/UPSTREAMS.md), [CONTRIBUTING.md](docs/CONTRIBUTING.md),
[BUILDING.md](docs/BUILDING.md), and [SECURITY.md](docs/SECURITY.md).

Pinned upstream build validation runs through
[GitHub Actions](.github/workflows/upstream-validation.yml).
