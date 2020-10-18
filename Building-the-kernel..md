This guide will teach you how to build your own version of this kernel.

I used [this guide](https://github.com/mintphin/lunecrash/wiki/Building) to compile the kernel, and modified it, i may add the zip part later.


1. Install `git`, `ccache`, `gcc` and `make`
2. Create the folder `toolchains` in your home directory
3. Download the [proton_clang](https://github.com/kdrag0n/proton-clang-build/releases) and [Linaro](https://releases.linaro.org/components/toolchain/binaries/7.4-2019.02/aarch64-linux-gnu/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu.tar.xz) crosscompilers and uncompress them in `toolchains`
4. Clone this kernel with `git clone https://github.com/antoine62/android_kernel_samsung_exynos7870`. If the download is too large, you can set the flag `--depth=1`.
5. Do the desired modifications (optional)
6. Modify `make_kernel.sh` so it points to your crosscompilers.
7. Start building by running `make_kernel.sh` on a terminal.

Done, kernel is in `output/arch/arm64/boot/Image.gz-dtb`.