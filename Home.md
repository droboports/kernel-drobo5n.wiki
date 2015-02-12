Kernel source code for the Drobo5N obtained from [here](http://support.drobo.com/app/answers/detail/a_id/434).

## How to compile modules

In the `kernel` folder:

```
source ../crosscompile.sh
make mrproper ARCH=arm CROSS_COMPILE=${HOST}-
cp ../config .config
make menuconfig ARCH=arm CROSS_COMPILE=${HOST}-
```

Pick the modules from the menu, and then:

```
make modules ARCH=arm CROSS_COMPILE=${HOST}- CFLAGS_MODULE="-DMODULE -mlong-calls"
find . -name "*.ko"
```

See the [releases](https://github.com/droboports/kernel-drobo5n/releases) page for pre-compiled modules.
