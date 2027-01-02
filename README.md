# Carbon Kernel

Carbon Kernel is a Linux-kernel-based project. This repository contains its x86-64
hardware configuration profile, upstream tracking guidance, and validation workflow.
It is not a complete operating system or distribution.

## Repository layout

- `linux/` is the separate upstream Linux source checkout; develop on its `carbon`
  branch and retain upstream history.
- `config/x86_64.fragment` describes selected upstream drivers and subsystems.
- `patches/linux/` documents any future Carbon-specific kernel patch series.
- `docs/` contains build, contribution, security, and upstream-tracking guidance.

The root `LICENSE` is retained as-is and does not replace Linux's licenses. The
GitHub Actions workflow builds the pinned upstream kernel with the Carbon
configuration profile; it does not claim that hardware was exercised.

See [UPSTREAMS.md](docs/UPSTREAMS.md), [CONTRIBUTING.md](docs/CONTRIBUTING.md),
[BUILDING.md](docs/BUILDING.md), and [SECURITY.md](docs/SECURITY.md).
