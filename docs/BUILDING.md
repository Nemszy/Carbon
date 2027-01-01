# Building and Testing

Use upstream build systems and build out of tree where supported. The
GitHub Actions workflow in `.github/workflows/upstream-validation.yml` builds
the pinned upstream baselines on `ubuntu-24.04`; it does not build Carbon
patches. It can be run with the Actions `workflow_dispatch` event and is also
triggered by relevant documentation/workflow changes pushed to `main`.

The workflow deliberately performs all compilation on GitHub-hosted runners,
not on developer workstations. A successful configuration is not a successful
build, and a successful build is not a test result.

## Linux kernel

The workflow installs these Ubuntu packages: `bc`, `bison`, `build-essential`,
`flex`, `libelf-dev`, `libncurses-dev`, `libssl-dev`, `perl`, and `python3`.
They provide the compiler, GNU make/binutils, Kconfig generators, and headers
needed for this x86-64 configuration/build. `dwarves`/`pahole` is optional for
BTF/DWARF configurations and is not selected by the workflow's `defconfig`.
Rust support is optional and is not selected by this baseline configuration;
when enabled, use the version requirements in the kernel's
`Documentation/rust/`.

```sh
cd linux
make O=build ARCH=x86_64 defconfig
make O=build ARCH=x86_64 -j2 bzImage
make O=build ARCH=x86_64 headers_check
make O=build ARCH=x86_64 -j2 kselftest
```

`headers_check` validates exported headers. `kselftest` builds the selftest
binaries; it does not execute them. Run selected tests from
`tools/testing/selftests/` on a suitable host with the built kernel booted;
many require privileges, kernel features, or other host dependencies. The
workflow does not boot the newly built kernel.

## systemd

systemd uses Meson and Ninja. For its baseline build, the workflow installs the
toolchain and generators `build-essential`, `gperf`, `meson`, `ninja-build`,
`pkg-config`, and `python3-jinja2`. It also installs `python3-pexpect` for tests.

The workflow installs these feature-library development packages:
`libacl1-dev`, `libapparmor-dev`, `libaudit-dev`, `libcap-dev`,
`libcryptsetup-dev`, `libcurl4-openssl-dev`, `libdw-dev`, `libelf-dev`,
`libfdisk-dev`, `libgcrypt20-dev`, `libidn2-dev`, `libkmod-dev`, `liblz4-dev`,
`liblzma-dev`, `libmount-dev`, `libpam0g-dev`, `libpcre2-dev`,
`libpwquality-dev`, `libseccomp-dev`, `libselinux1-dev`, `libssl-dev`, and
`libzstd-dev`. Meson's feature summary determines which available features are
enabled; the package list is not a promise that every optional feature is
compiled or tested.

The workflow does not install Xen, RPM tooling, Valgrind, bootloader tools, or
documentation generators. Features requiring those remain optional and are
not covered. Inspect the Meson summary in the Actions log for the exact
enabled/disabled features in each run. Upstream `README.md`, `docs/`, and Meson
options remain authoritative for other hosts/configurations.

```sh
cd systemd
meson setup build --buildtype=debugoptimized
ninja -C build -j2
meson test -C build --no-rebuild --print-errorlogs --num-processes 2
```

Meson tests can still fail or be skipped when runner capabilities, namespaces,
root access, or kernel features are unavailable. Do not use these commands to
install over the host system.

## Validation Results

No successful full kernel build, systemd build, or project test run has yet
been recorded. A local Linux build was terminated when compilation was moved
to GitHub Actions; it must not be counted as a pass. Local Linux defconfig and
systemd Meson configuration checks had succeeded previously, but those are
configuration results only. The pinned workflow must complete before build or
test results can be reported. Update this section with the Actions run URL,
commit IDs, result, and any warnings/failures after it finishes.
