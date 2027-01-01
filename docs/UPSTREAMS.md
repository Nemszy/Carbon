# Upstream Repositories

Carbon maintains Linux and systemd as separate repositories with upstream
history. No upstream commit is rewritten, and no Carbon changes are present at
initialization. Linux is a single-branch partial clone: it retains the complete
`master` commit history and current source tree, while historical blobs are
fetched from upstream on demand. Other Linux release branches are fetched when
needed.

| Project | Official upstream | Upstream branch | Carbon branch |
| --- | --- | --- | --- |
| Linux | <https://github.com/torvalds/linux> | `master` | `carbon` |
| systemd | <https://github.com/systemd/systemd> | `main` | `carbon` |

The initial Carbon baselines and the current GitHub Actions validation pins are
Linux `4282ca8931bb8199f569bb2bb46752b22b6b31f4` and systemd
`08a20da6fb2d027663ef779d2d37f4aaa3a32cb2`. CI checks out these exact upstream
commits; it does not build Carbon patches.

The remote named `upstream` points to the official repository. The local
`carbon` branch starts at the verified upstream tip and tracks
`upstream/master` for Linux or `upstream/main` for systemd. There is no Carbon
hosted fork URL configured: the workspace's root `origin` is the Carbon
project repository, not a source-fork remote. Once separate Carbon-hosted
repositories exist, add each as `origin` in its corresponding checkout. Do not
push either project into the root Carbon repository.

## Synchronization

Run these from the relevant project directory, with local changes committed or
otherwise safely saved first:

```sh
git fetch upstream --tags
git switch carbon
git merge --no-ff '@{upstream}'
```

Review the merge and upstream release notes, run the project's documented
checks, then commit the merge. Do not rebase or rewrite commits already shared
from a Carbon fork. For an urgent security fix, prefer the corresponding
upstream stable release or upstream fix commit; document any unavoidable
backport in the relevant patch record. Record release baselines with
`git describe --tags --always` and the exact commit ID in release notes.

## Initial upstream tips

The official refs were reachable during initialization. Exact checked-out
commit IDs and the available tags are verified after cloning and can be read
at any time with:

```sh
git -C linux rev-parse HEAD
git -C systemd rev-parse HEAD
git -C linux describe --tags --always
git -C systemd describe --tags --always
```

Linux tags are fetched separately because the source clone omits them by
default:

```sh
git -C linux fetch upstream --tags
```

To fetch a specific Linux release branch when needed, use its exact upstream
ref, for example:

```sh
git -C linux fetch upstream refs/heads/linux-6.12:refs/remotes/upstream/linux-6.12
```
