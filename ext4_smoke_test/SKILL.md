---
name: ext4_smoke_test
description: Run ext4 smoke tests using kvm-xfstests in a QEMU/KVM virtual machine. Use this when asked to run ext4 tests, xfstests, smoke tests, or filesystem regression tests.
invocation_policy: automatic
---

## Overview

This skill runs ext4 xfstests smoke tests inside a QEMU/KVM virtual machine.
It uses the `kvm-xfstests` test framework with a pre-configured VM environment.

## VM Environment

- **VM directory**: `/home/zhangyi/qemu/x86_smoke_1/`
- **Start script**: `/home/zhangyi/qemu/x86_smoke_1/start_vm.sh`
- **Root filesystem**: `root_fs.img.amd64`
- **Test disks**: `vdb` through `vdj` — symlinks in `disks/` pointing to
  `/tmp/x86_smoke_1/disks/` (tmpfs-backed images, auto-created by kvm-do-setup)
- **VM resources**: 2 CPUs, 2048 MB RAM (configured in `config.kvm`)
- **Primary filesystem type**: ext4 (configured in `config.common`)

## How start_vm.sh Works

```bash
bash start_vm.sh <kernel_selector> [kvm-xfstests options...] <test_spec>
```

The script:
1. Takes the first argument as a **kernel selector** (e.g. `dev`), selects
   the corresponding kernel bzImage and modules tarball, then shifts it off.
2. Passes `$PWD` as the **first positional argument** to `kvm-xfstests`.
   The kvm-xfstests script consumes this as `KVM_XFSTESTS_TEST_BASE_DIR`
   (and shifts it off before parsing remaining options). This tells
   kvm-xfstests where to find the VM's `config.kvm`, `disks/`, and
   `root_fs.img`.
3. Remaining arguments are forwarded directly to `kvm-xfstests` as options
   and test specifications.

**Therefore the script MUST be run from the VM directory** so that `$PWD`
resolves to `/home/zhangyi/qemu/x86_smoke_1`.

## Test Disk Management

The `config.kvm` in the VM directory references disks via
`$KVM_XFSTESTS_TEST_BASE_DIR/disks/` (i.e. the VM directory's `disks/`
subdirectory). These are symlinks pointing to `/tmp/x86_smoke_1/disks/`.

When disks don't exist, kvm-xfstests automatically invokes `kvm-do-setup`,
which:
1. Creates raw disk images under `/tmp/x86_smoke_1/disks/` (tmpfs-backed,
   fast I/O, no persistent disk space consumed).
2. Creates symlinks in `$KVM_XFSTESTS_TEST_BASE_DIR/disks/` pointing to
   those tmpfs images.

Disk images are automatically recreated after each reboot (since `/tmp` is
tmpfs). No manual disk setup is needed.

## Kernel Selection

The start script takes a kernel selector as the first argument.
Currently supported selectors:

- **`dev`**: Uses the mainline development kernel
  - Kernel: `~/build/x86_mainline_dev_vm/arch/x86_64/boot/bzImage`
  - Modules: `~/build/x86_mainline_dev_vm/modules.tar.xz`

## Usage

### Run smoke tests (most common)

```bash
bash start_vm.sh dev smoke
```

This boots the dev kernel in KVM and runs the standard ext4 smoke test suite
across all default configurations (4k, 1k, ext3, encrypt, nojournal,
ext3conv, adv, dioread_nolock, data_journal, bigalloc_4k, bigalloc_1k).

### Run full test suite

```bash
bash start_vm.sh dev full
```

### Run specific tests

```bash
bash start_vm.sh dev ext4/001 generic/001
bash start_vm.sh dev -g quick
```

### Run with specific filesystem configuration

```bash
bash start_vm.sh dev -c 4k smoke
bash start_vm.sh dev -c 1k smoke
bash start_vm.sh dev -c nojournal smoke
bash start_vm.sh dev -c data_journal smoke
bash start_vm.sh dev -c bigalloc_4k smoke
```

Available ext4 configurations:
`4k`, `1k`, `ext3`, `nojournal`, `ext3conv`, `metacsum`, `dioread_nolock`,
`data_journal`, `bigalloc_4k`, `bigalloc_1k`, `inline`

### Run with extra mount options

```bash
bash start_vm.sh dev -m buffered_iomap smoke
```

### Enter interactive shell (for debugging)

```bash
bash start_vm.sh dev shell
bash start_vm.sh dev maint
```

## Execution

All commands MUST be run from the VM directory (so `$PWD` is correct):

```bash
# Using workdir parameter in Bash tool calls (preferred):
workdir="/home/zhangyi/qemu/x86_smoke_1"
command="bash start_vm.sh dev smoke"

# Or equivalently:
cd /home/zhangyi/qemu/x86_smoke_1 && bash start_vm.sh dev smoke
```

Set a generous timeout (e.g. 600000ms for smoke, longer for full) since
tests run inside the VM and take time.

## Serial Consoles and Debugging

- **Main console**: stdio (interactive, supports magic-sysrq via Ctrl-a b)
- **Serial ports**: telnet on localhost:7500, 7520, 7521
- **GDB**: tcp on localhost:7522
- **QEMU monitor**: telnet on localhost:7523

## Prerequisites

1. The kernel and modules must be built first. If they are not available,
   run `bash main_build_kernel.sh` from `/home/zhangyi/code/linux-dev/`
   before starting the VM.
2. `kvm-xfstests` must be installed and available in PATH
   (currently at `/home/zhangyi/bin/kvm-xfstests`, which is a wrapper
   that sets `KVM_XFSTESTS_DIR` and execs
   `/home/zhangyi/code/xfstests-bld/run-fstests/kvm-xfstests`).

## Typical Workflow

1. Build the kernel: `bash main_build_kernel.sh` (from kernel source tree)
2. Run smoke tests: `bash start_vm.sh dev smoke` (from VM directory)
3. If smoke tests pass, optionally run full: `bash start_vm.sh dev full`

## Interpreting Results

- Look for the **Summary report** section at the end of output.
- Each test under each configuration shows `Pass`, `Fail`, or `Skip`.
- The final **Totals** line shows: tests run, skipped, failures, errors.
- A clean run shows `0 failures, 0 errors`.
- Log files are saved under
  `/home/zhangyi/code/xfstests-bld/run-fstests/logs/`.

## Notes

- The `-N` flag is already included in start_vm.sh to enable networking
  in the VM (uses user-mode networking when not root).
- Without `-c`, tests run against **all** default ext4 configurations.
  Use `-c <config>` to limit to a single configuration for faster runs.
- The smoke test is a curated subset of xfstests designed to catch common
  ext4 regressions quickly. The full suite is significantly longer.
