# KGSL on the LG V30 (joan)

This fork ports Qualcomm's open KGSL driver to the LG V30 (MSM8998, Adreno
540) on mainline Linux, for the LineageOS 24.0 (Android 17) port.

| Branch | Kernel | Status |
|---|---|---|
| `joan-7.3` | Linux 7.3 | current experimental Android 17 stack: GLES 3.2 (`V@0490.0`), Vulkan 1.1.128, RGB565 fix and limited sleep/wake validation; intermittent reboots remain open |
| `joan-6.18` | Linux 6.18 | earlier bring-up, kept for reference |

Pair it with [ion_legacy](https://github.com/kernel86-64/ion_legacy), which
provides the 64-bit `/dev/ion` ABI over the mainline dma-buf heaps. Both are
used with `msm.separate_gpu_kms=1`: DRM owns the display, KGSL owns the GPU.

Changes on top of the upstream driver:

- `adreno`: skip the 27 MHz slumber OPP that the mainline msm8998 DT carries;
  it has no DDR bandwidth and must never become the default KGSL power level.
- `kgsl_iommu`: never touch the per-context SMMU registers once the global
  registers are secured, otherwise the XPU hard-resets the SoC after the zap
  shader on joan.
- `adreno_a5xx`: clear `ADRENO_DEVICE_GPMU_INITIALIZED` before the RBBM
  software reset in `a5xx_start()`, so the GPMU is re-initialised.

Build against an Android kernel tree:

```sh
make -C "$KERNEL_SRC" O="$KERNEL_OUT" M="$PWD" MO="$MODULE_OUT" \
    ARCH=arm64 LLVM=1 modules
```

As of 2026-11-29 the
[device tree](https://github.com/kernel86-64/android_device_lge_joan) builds and
installs this module by default using Lineage `TARGET_KERNEL_EXT_MODULES` and
`MO` output directories under `out/.../KERNEL_OBJ/external`. Its source is synced
at `device/lge/joan/modules/kgsl_joan`; `CONFIG_QCOM_KGSL=m` remains valid inside
an Android build, and devfreq headers are resolved from the kernel source tree.
Use a configured matching kernel/toolchain for the standalone command above.
Preserve out/ccache and inspect a dry run before compiling.

The working userspace is Qualcomm allocator 2.0/mapper 2.1 plus joan HWC3 and
legacy-gralloc-enabled libui. KGSL does not supply these blobs or a compositor.
The current phone boots without scratch/overlayfs; old overlays are not a
required part of this stack and can hide incompatible files after an update.

On 2026-12-01, GPU hangs were followed by a NULL-PC kernel Oops on the test
phone, including with the normal 1555-MHz DDR ceiling. The A5xx function table
was missing `gx_is_on`, which `dispatcher_do_fault()` calls unconditionally
through `adreno_gx_is_on()`. The old installed ELF has a zero callback slot
without a relocation. This branch now supplies the callback using clock and
GX power-domain/regulator state, without reading powered-off GPU registers.
The module compiled against the matching 7.3 tree and Android booted with the
fixed module loaded on #44-k64. Live recovery was then observed on a real GPU
fault (`t=583.29s`, `RBBM: GPC error` on `com.android.systemui`): KGSL did not
Oops, captured a full 1.2 MiB GPU snapshot (`fe300000++0x992e4`), reset the
GPU, replayed context 10 (`policy 2`), and continued running without rebooting
(verified through 30 additional UI animation cycles with zero new faults). All
other missing A5xx `adreno_gpudev` callbacks in common/A5xx paths are
NULL-guarded. The root cause of the intermittent hardware `GPC error` / `GPU
hang` itself remains open for further snapshot analysis.

Six successful historical sleep/wake/unlock cycles are limited validation,
not proof of long-term suspend or power stability. Native QHD/FHD resolution
work belongs to the panel/MSM DSI and device density configuration, not this
KGSL driver.

---

## Upstream KGSL reference

The following upstream integration notes describe the original Qualcomm driver.
Use the joan device-tree integration above for this port.

This repository contains the source code of KGSL driver for the Adreno family
of GPUs. Required to use hardware accelerated OpenGL, compute and Vulkan on
Qualcomm Snapdragon targets.

KGSL is responsible for:
- GPU memory management
- Command submission to GPU
- GPU Power management
- Providing debug and profiling interface to userspace

### Upstream branches

Original upstream development branch: gfx-kernel.le.0.0

### Upstream Yocto build

This source code can be built using recipe file related to kgsl in meta-qcom
project, which is designed for Qualcomm-based platforms.

Steps for compilation:
- Modify the KGSL driver code as required and generate a corresponding patch
  file.
- Git clone meta-qcom project https://github.com/qualcomm-linux/meta-qcom.git .
- Integrate the patch into the kgsl related recipe file located at
  meta-qcom/recipes-graphics.
- Compile the project. Please refer to the README.md file provided in the
  meta-qcom repository.

### Getting in contact

Problems specific to the KGSL driver can be reported in the Issues section of
this repository.

### License
This driver is released under the GPL-2.0 license. See LICENSE.txt for details.
