# StormBreaker-OSS Kernel Manifest (rodin / MT6899)

Manifest for building the **StormBreaker-OSS** kernel for POCO X7 Pro (`rodin`, MT6899) using Kleaf/Bazel on top of AOSP `android15-6.6-lts`.

## Download the Source

```bash
mkdir oss-kernel && cd oss-kernel
repo init -u https://github.com/xKIROxKUNx/kernel_manifests.git -b rodin
repo sync -j4 --no-tags
```

## Included Repositories

| Path | Repository | Branch |
| :--- | :--- | :--- |
| `kernel-6.6` | [xKIROxKUNx/StormBreaker-Rodin](https://github.com/xKIROxKUNx/StormBreaker-Rodin) | `StormBreaker-OSS` |
| `kernel_device_modules-6.6` | [Eron-Evan/android_kernel_device_modules-6.6](https://github.com/Eron-Evan/android_kernel_device_modules-6.6) | `17.0` |
| `vendor/mediatek/kernel_modules` | [Eron-Evan/android_vendor_mediatek_kernel_modules](https://github.com/Eron-Evan/android_vendor_mediatek_kernel_modules) | `16.2` |

## Credits

- [@rexprjkt](https://github.com/rexprjkt), claxten10, yorokobimaster, rexix01, R0rt1z2 for the Rodin OSS kernel bringup
- [@Eron-Evan](https://github.com/Eron-Evan) for maintaining the Rodin OSS forks and manifest base
