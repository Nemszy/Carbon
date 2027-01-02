# Building and Testing

The GitHub Actions workflow in `.github/workflows/upstream-validation.yml` checks out pinned upstream Linux on `ubuntu-24.04`, applies the Carbon x86-64 profile, validates the resolved Kconfig values, builds the kernel image and modules, exports UAPI headers, and runs supported selftests. It can also be started with the Actions `workflow_dispatch` event. Builds and tests belong in Actions; the workflow does not boot the newly built kernel.

## Kernel configuration and build

The workflow installs `bc`, `bison`, `build-essential`, `flex`, `libelf-dev`, `libncurses-dev`, `libssl-dev`, `perl`, `python3`, and `rsync`. `rsync` is required by `headers_install`. `dwarves`/`pahole` is optional and not selected by this profile. Rust support remains optional and follows the requirements in upstream `Documentation/rust/`.

Equivalent configuration and build steps from the Linux checkout are:

```sh
make O=build ARCH=x86_64 defconfig
scripts/kconfig/merge_config.sh -m -O build build/.config ../config/x86_64.fragment
make O=build ARCH=x86_64 olddefconfig
make O=build ARCH=x86_64 -j2 bzImage modules
make O=build ARCH=x86_64 headers_install INSTALL_HDR_PATH=build/headers
make O=build ARCH=x86_64 -j2 kselftest-install
```

The profile selects upstream DRM/KMS, network, storage, input, audio, power, and filesystem drivers. Device drivers and optional filesystems are generally modules; core boot, networking, and display interfaces remain available as built-ins where appropriate. DHCP client/server operation is userspace behavior, not a kernel driver or kernel configuration option.

## Firmware and userspace dependencies

The kernel does not bundle vendor firmware. Many Intel graphics generations need matching GuC/HuC firmware for selected features; AMDGPU and some Nouveau devices request generation-specific firmware; Intel `iwlwifi`, Realtek `rtw88`/`rtw89`, and MediaTek `mt76` adapters can also require firmware files. Use firmware matching the device from the upstream `linux-firmware` project, and check each driver's kernel log and upstream documentation for exact filenames. Wireless regulatory operation also depends on the regulatory database and userspace loading/policy. Firmware availability is distinct from enabling or building a driver.

Userspace supplies DHCP clients/servers, Wi-Fi management, nftables policy, graphics stacks, and GPU compute runtimes. Upstream DRM drivers expose the kernel interfaces available for their supported hardware; enabling them does not provide a userspace compute API or guarantee compute support for every GPU. This project does not package those userspace components.

## Selftests and environment limits

`kselftest-install` builds and stages upstream selftests; the workflow runs selected low-risk suites and attempts the networking suite only when the runner can create a network namespace. A failed namespace preflight is logged as a runner limitation and the namespace-dependent suite is skipped. Failures after a successful preflight remain test failures and are preserved in the uploaded logs. The workflow does not currently boot the built kernel, so neither passing nor failing runtime tests establish behavior of that image.
