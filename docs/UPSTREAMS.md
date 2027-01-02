# Upstream Linux

Carbon Kernel follows upstream Linux without rewriting upstream history. The Linux source checkout is separate from this project-level repository; retain upstream commits and carry any Carbon-specific changes as a small, documented patch series until there is a clear reason to maintain them in the source branch.

| Project | Official upstream | Upstream branch | Carbon branch |
| --- | --- | --- | --- |
| Linux | <https://github.com/torvalds/linux> | `master` | `carbon` |

The initial kernel baseline and current GitHub Actions pin are `4282ca8931bb8199f569bb2bb46752b22b6b31f4`. CI checks out this exact upstream commit and applies `config/x86_64.fragment`; it does not build Carbon kernel patches. The root repository's `origin` is Carbon project guidance, not a Linux source fork. Add a Carbon kernel fork as the Linux checkout's `origin` only when one exists.

## Synchronization

Run from the Linux checkout after safely saving local changes:

```sh
git fetch upstream --tags
git switch carbon
git merge --no-ff '@{upstream}'
```

Review the merge and upstream release notes, validate the effective configuration, build, and run relevant tests before publishing. Do not rebase or rewrite commits already shared from a Carbon fork. For urgent security updates, prefer the corresponding upstream stable fix and document any necessary backport.

Record the exact commit with `git rev-parse HEAD` and a release description with `git describe --tags --always`. Linux tags may be fetched separately if the checkout omits them:

```sh
git fetch upstream --tags
```

To fetch a specific maintained release branch, use its exact upstream ref, for example:

```sh
git fetch upstream refs/heads/linux-6.12:refs/remotes/upstream/linux-6.12
```
