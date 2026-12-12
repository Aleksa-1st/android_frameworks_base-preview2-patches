# SM-T560 Preview 2 changes for frameworks/base

This repository supplies the Preview 2 source patch for the Wi-Fi Samsung Galaxy Tab E SM-T560, running LineageOS 19.1 on Android 12L. Restore HAL1 Java/JNI bindings, use the gtelwifi brightness behavior and flush extracted native libraries before publication.

Apply preview2.patch at frameworks/base on upstream commit 3676eb651a39b95dda31807c3af644fedc9fe7ce. The patch reconstructs Git tree 2b7998e5b7716b49e2c28c7fd2a4f71a5e408fe8. The manifest pins the original upstream checkout and the helper validates the patch digest and reconstructed tree before applying it. [Upstream repository](https://github.com/LineageOS/android_frameworks_base) · [Pinned manifest](https://github.com/NikeDudeeGAMER/android_manifest_gtelwifi_preview2).

AOSP, LineageOS and the Preview 2 port contributors retain attribution. ORIGIN.json records the upstream revision and the published Preview 2 source series that supplied these updates. Upstream commits and file-level notices remain available in the pinned source. The Apache 2.0 license and relevant upstream notice files accompany the patch. File-specific terms continue to apply to the corresponding source.

The patch is intended for the published Preview 2 source baseline. A fresh Android build and hardware qualification remain pending. [Preview 2 release and source archive](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/tag/preview-2).
