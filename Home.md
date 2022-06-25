Welcome to the rpi-linux wiki!

## How to build a custom raspberry pi kernel.

1) Clone kernel source:  
```
git clone https://github.com/pariwat/rpi-linux.git
```

2) Make a kernel configuration:   
  ```
  cd linux
  KERNEL=kernel8
  make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2711_defconfig
  ```

3) Build kernel image
```
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- Image.gz modules dtbs
```
