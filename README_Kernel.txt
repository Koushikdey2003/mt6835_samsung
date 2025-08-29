########################################################################################################
1. How to Build
   - get Toolchain
      Please decompress the compressed file OPENSOURCE_E156BXXU1AXB5_CL28446228_Kernel.tar.gz
      Get the proper toolchain packages from AOSP or CodeSourcery or ETC.
      (clang/host/linux-x86/clang-r450784e/bin/aarch64-linux-gnu-)

   - Set Build Environment and Export Target Config
      $ cd kernel-5.15
      $ python scripts/gen_build_config.py --kernel-defconfig m15x_00_defconfig
                                            --kernel-defconfig-overlays "entry_level.config"
                                            -m user -o ../out/target/product/m15x/obj/KERNEL_OBJ/build.config

      $ export ARCH=arm64
      $ export CROSS_COMPILE="aarch64-linux-gnu-"
      $ export CROSS_COMPILE_COMPAT="arm-linux-gnueabi-"
      $ export OUT_DIR="../out/target/product/m15x/obj/KERNEL_OBJ"
      $ export DIST_DIR="../out/target/product/m15x/obj/KERNEL_OBJ"
      $ export BUILD_CONFIG="../out/target/product/m15x/obj/KERNEL_OBJ/build.config"

   - To Build
      $ cd ../kernel
      $ ./build/build.sh

2. Output Files
   - Kernel : out/target/product/m15x/obj/KERNEL_OBJ/kernel-5.15/arch/arm64/boot/Image.gz
   - module : out/target/product/m15x/obj/KERNEL_OBJ/*.ko

3. How to Clean
   $ make clean
########################################################################################################
