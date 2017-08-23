
***
   export ARCH=arm  
   export CROSS_COMPILE="/path/to/cross/compiler"  
   export CROSS_COMPILE_BH=${CROSS_COMPILE}  
   make mrproper  
   ./build.pl -f spi -b armada_38x_helios4
***

To compile using Ubuntu 16.04 cross compiler, please apply [this patch](https://github.com/armbian/build/blob/master/patch/u-boot/u-boot-mvebu/tools-bin_hdr-compiler-fixes.patch)  
Other option, use Linaro cross compiler 4.9.4 arm-gnueabi ([toolchain](https://releases.linaro.org/components/toolchain/binaries/4.9-2017.01/arm-linux-gnueabi/))


**Notes:**

Failed to compile using Ubuntu 16.04 cross compiler (gcc 5 and gcc 4.9) due to stack protector. **_Apply the aforementioned patch._**  
Failed to compile using Linaro cross compiler 4.9.4 arm-gnueabihf (error about hard float VFP). _**Use soft-float compiler**_
