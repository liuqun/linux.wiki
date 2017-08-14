**定制树莓派内核源码, 通过树莓派SPI接口加载并访问TPM2.0设备**

所需硬件: X86主机一台, 树莓派3B开发板一套, 大容量Micro-SD卡一张

所需软件: Ubuntu Linux虚拟机, gcc-arm-linux-gnueabihf交叉编译器（`sudo apt-get install gcc-arm-linux-gnueabihf`）, 任意版本树莓派固件（推荐使用[最新版固件](https://www.raspberrypi.org/downloads/raspbian/)）

- 下载定制的树莓派内核源码包或下载官方源码包后自己打补丁
```
git clone --depth=1 https://github.com/liuqun/linux.git --branch rpi-4.9.y-devel
```

```
cd linux
```

- 应用默认的内核配置文件bcm2709_defconfig
```
make ARCH=arm bcm2709_defconfig
```

- 进入交互式菜单
```
make ARCH=arm menuconfig
```

- 到menuconfig菜单选中Drivers----Char---TPM
然后选中TPM1.3/TPM2.0 native SPI模块
保存内核配置文件

- 编译内核
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- zImage dtbs modules -j 16
```

- 将新内核安装到树莓派SD卡（此处为覆盖式安装, 如果不放心请自行备份SD卡上的两个分区）
```
scripts/mkknlimg arch/arm/boot/zImage   /media/$USER/boot/kernel7.img
cp arch/arm/boot/dts/*.dtb              /media/$USER/boot/
cp arch/arm/boot/dts/overlays/*.dtb*    /media/$USER/boot/overlays/

sudo make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- modules_install INSTALL_MOD_PATH=/media/$USER/【根文件系统分区】
```

- 开机后检查/dev/tpm0设备文件是否已经加载就绪
```
ls -l /dev/tpm0
```