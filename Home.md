**定制树莓派内核源码, 通过树莓派SPI接口加载并访问TPM2.0设备**
测试: 刘群
硬件: 树莓派3B + 预装任意版本树莓派固件的大容量SD卡

- 下载
```
git clone --depth=1 git@github.com:liuqun/linux.git --branch rpi-4.9.y-devel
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
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- zImage dtbs modules -j 16

- 将新内核安装到树莓派SD卡（此处为覆盖式安装, 如果不放心请自行备份SD卡上的boot分区）
sudo make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- modules_install INSTALL_MOD_PATH=/media/liuqun/【SD卡root分区序号】

scripts/mkknlimg arch/arm/boot/zImage   /media/liuqun/boot/kernel7.img
cp arch/arm/boot/dts/*.dtb              /media/liuqun/boot/
cp arch/arm/boot/dts/overlays/*.dtb*    /media/liuqun/boot/overlays/

- 开机后检查/dev/tpm0设备文件是否已经加载就绪
ls -l /dev/tpm0