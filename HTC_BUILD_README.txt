defconfig file: vendor/sm8150_defconfig

Download:
========
Download the corresponding official android toolchain:

linux-x86:
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9

darwin-x86:
git clone https://android.googlesource.com/platform/prebuilts/gcc/darwin-x86/aarch64/aarch64-linux-android-4.9

Download LLVM6.0 toolchain:
http://releases.llvm.org/download.html#6.0.0

Build the kernel:
=================
set the following environment variables:

$ mkdir -p out
$ make ARCH=arm64 CROSS_COMPILE=<path-to-toolchain>/bin/aarch64-linux-android- REAL_CC=<path-to-llvm-toolchain>/bin/clang CLANG_TRIPLE=aarch64-linux-gnu- O=out vendor/sm8150_defconfig
$ make ARCH=arm64 CROSS_COMPILE=<path-to-toolchain>/bin/aarch64-linux-android- REAL_CC=<path-to-llvm-toolchain>/bin/clang CLANG_TRIPLE=aarch64-linux-gnu- O=out -j16 DTC_EXT=/media/opensource/T4/workspace_T4/RTX_LNR_P90_SENSE10GP_SPCS/134/patch/dtc CONFIG_BUILD_ARM64_DT_OVERLAY=y    

Output binary files:
====================
After the build process finishes, the kernel image will be located at out/arch/arm64/boot/Image.lz4-dtb


For additional information:
===========================
http://htcdev.com

