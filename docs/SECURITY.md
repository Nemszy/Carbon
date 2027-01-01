# Security Updates

Treat upstream Linux stable releases/advisories and systemd upstream security
announcements as the primary sources for fixes. Subscribe to the upstream
project security and release channels and monitor distribution-relevant
vulnerabilities.

For each update:

1. Fetch the official remote and tags; identify the affected Carbon baseline
   and the upstream fixed release or commit.
2. Prefer merging the applicable upstream stable/release history into the
   Carbon development branch. If a release cannot wait, apply the smallest
   upstream-authored fix that is valid for the maintained baseline and record
   its upstream commit and rationale.
3. Review conflicts and the complete resulting diff, then run the relevant
   configuration, build, and tests from [BUILDING.md](BUILDING.md).
4. Record the affected versions, upstream references, validation, and release
   action in the project's change/release notes. Do not publish unverified
   claims or silently drop a patch during synchronization.

Keep embargoed vulnerabilities in the upstream project's coordinated
disclosure process. Do not put embargoed details in public Carbon issues or
patch records. This repository does not yet define a private security contact;
configure one before distributing Carbon releases.
