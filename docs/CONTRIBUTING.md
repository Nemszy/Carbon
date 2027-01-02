# Contributing

Keep Carbon Kernel focused on Linux and preserve all upstream copyright and license notices. Follow Linux `Documentation/` guidance and upstream coding/testing conventions in addition to these Carbon rules.

- Develop on the project's `carbon` branch; do not commit Carbon changes to an upstream-tracking branch.
- Keep changes small, reviewable, and compatible with upstream Linux. Do not remove upstream functionality or make unrelated core changes.
- Send generally useful fixes upstream where appropriate. Keep platform-specific changes as documented, reviewable patches until there is a clear reason to carry them in the source branch.
- Store any kernel patch series in `patches/linux/` in this root repository. Use ordered `git format-patch` output and document its purpose, upstream status/reference, affected version, validation, and refresh/removal conditions. There are no patches at initialization.
- Do not add Carbon-authored Python code or tooling. Retain upstream files and build tooling as required; do not delete or rewrite upstream files to enforce this rule.
- Include test commands and results in change descriptions. Never report an unrun build or test as passing.
- Do not change licensing. Preserve upstream history and all original notices.

Before publishing, inspect `git diff --check`, the complete patch, and the project-specific validation guidance in [BUILDING.md](BUILDING.md). Keep security-sensitive changes coordinated through the maintainers described in [SECURITY.md](SECURITY.md).
