# The HDMI2CSI module

##### Quicklinks
* [Drivers](https://github.com/InES-HPMM/linux-l4t/wiki/hdmi2csi#drivers)
* [Compiling (or use our prebuilt image)](https://github.com/InES-HPMM/linux-l4t/wiki/hdmi2csi#compiling-the-kernel-and-drivers)
* [Capturing Video](https://github.com/InES-HPMM/linux-l4t/wiki/hdmi2csi#capturing-hdmi-video-with-the-hdmi2csi-module)
* [Future Development](https://github.com/InES-HPMM/linux-l4t/wiki/hdmi2csi#future-development)
* [Tests](https://github.com/InES-HPMM/linux-l4t/wiki/hdmi2csi#tests)

----

### Introduction
The High-Performance Multimedia Group has developed a High Definition Multimedia Interface (HDMI®) to MIPI®Camera Serial Interface Type 2 (CSI-2) converter module (HDMI2CSI) as a plug in to the [NVIDIA Jetson TX1 development kit](http://www.nvidia.com/object/jetson-tx1-dev-kit.html).

The HDMI2CSI module supports 4K video resolution for next-generation embedded Ultra High Definition video applications. The HDMI2CSI module offers two 4K/2K HDMI video and audio streams to be simultaneously converted in MIPI CSI-2 video and TDMI audio format that can be processed by the Jetson TX1 processor.

More information about the hardware as well as contact information for ordering is available at the [HPMM-blog](https://blog.zhaw.ch/high-performance/2016/05/20/4k-hdmi-to-csi-interface-for-tx1-evalboard/).

<img src="https://cloud.githubusercontent.com/assets/19492370/15536503/d9d2a564-2271-11e6-90bf-0fccabc76d8f.png" alt="hdmi2csi_tx1-1-676x615" width="400px;"/>

Fig. 1:  The HDMI2CSI Board attached to the [Nvidia TX1 Evaluation Board](http://www.nvidia.com/object/jetson-tx1-dev-kit.html)

## Drivers
The drivers to use the HDMI2CSI board are available in the https://github.com/InES-HPMM/linux-l4t/ repository. There are different branches for different versions of the underlying operating system. The OS is [Linux4Tegra](https://developer.nvidia.com/embedded/linux-tegra) from Nvidia, which is based on the Linux kernel 3.10. The _hdmi2csi/l4t-r23-1_ branch is a fork of the [tegra-l4t-r23.1 tag](http://nv-tegra.nvidia.com/gitweb/?p=linux-3.10.git;a=commit;h=cdddc523aafea574cd2d83d6f3455ae403b27354) by Nvidia with custom drivers for the TC358840 HDMI-to-CSI bridge chip on top. There is also a branch for the newest Release R24.1 and a development branch for new driver features. 

#### Features
The supported features vary based on the branch:

| **Branch** | **L4T Version** | **Dynamic Format Resolve** | **HDMI-In Ports** | **Max. Resolution** | **Status** | **EDID** | **Audio** |
| ---------- | --------------- | --------------- | -------------------------- | ------------------- | ---------------------- | -------- | --------- |
| **[hdmi2csi/l4t-r24-2.1](https://github.com/InES-HPMM/linux-l4t/tree/hdmi2csi/l4t-r24-1-dev-4K)** | R24.2.1 | Yes | A and B (requires U-Boot modification, see [#1](https://github.com/InES-HPMM/linux-l4t/issues/1) | [2160p30](https://github.com/InES-HPMM/linux-l4t/wiki/io-modes) | Under active development | Fixed. Native: 2160p30, 1080p50. Extended: 2160p30, 1080p60, 720p29.97/30, 1080p30, 1080p50, 1080p29.97/30.  | Stereo Capture on HDMI In Port B with separate cable |
| **[hdmi2csi/l4t-r24-1-dev-4K](https://github.com/InES-HPMM/linux-l4t/tree/hdmi2csi/l4t-r24-1-dev-4K)** | R24.1 | Yes | A (B can be used parallel from commit [a2b2fc9](https://github.com/InES-HPMM/linux-l4t/commit/a2b2fc94117be2974fae2919353f55f66e8174fb) | [2160p30](https://github.com/InES-HPMM/linux-l4t/wiki/io-modes) | Development stopped | Fixed (checksum error) | - |

Deprecated: [hdmi2cs/l4t-r23-1](https://github.com/InES-HPMM/linux-l4t/tree/hdmi2csi/l4t-r23-1), [hdmi2cs/l4t-r23-1-dev-4K](https://github.com/InES-HPMM/linux-l4t/tree/hdmi2csi/l4t-r23-1-dev-4K), [hdmi2cs/l4t-r24-1](https://github.com/InES-HPMM/linux-l4t/tree/hdmi2csi/l4t-r24-1) 

#####Drivers for L4T R24.2.1 
**Work In Progress!**

[hdmi2csi/l4t-r24-2.1](https://github.com/InES-HPMM/linux-l4t/tree/hdmi2csi/l4t-r24-2.1)

A first port of our drivers for L4T R24.2.1 is available. We have successfully tested HDMI capture of 3840x2160p30 on HDMI-A, but it is still very much in development. We expect to solve most of the issues in the coming days. 

Before building Image/modules/dtbs, make sure to load the correct kernel configuration for the hdmi2csi board: `make tegra21_hdmi2csi_defconfig`

If you are interested in contributing to driver development, please contact us via email (kamm@zhaw.ch) or via this repository.
###### Issues:
* HDMI-Capturing on HDMI-B is temporarily disabled due to the init failing --> [Workaround Pinmux](https://github.com/InES-HPMM/linux-l4t/issues/1)
* Note that we are building the drivers on R24.2**.1** (even newer than 24.2). Please use a compatible Root-FS (e.g. the Ubuntu16.04 coming with the new Jetpack 2.3**.1**)
* Nvidia has introduced the driver for the TC358840 in 24.2, but we are not (yet) compatible with their camera implementation. Nvidia seems to currently only support max. 4 CSI lanes and capturing for 1080p60. Therefore we will wait until they support full 8 CSI lanes and capturing 2160p30 before possibly using their interfaces for the TC358840.
  * It should still be possible to use the new Multimedia API with our new drivers. We will publish more information as soon as we have tested this.
  * If you are interested in the TC358840 implementation of NVidia, take a look at http://nv-tegra.nvidia.com/gitweb/?p=linux-3.10.git&a=search&h=4206e3f9c9b3a1757c36bb798ca751c09e2db8c5&st=commit&s=tc358840
  * Note that the dt-bindings we use currently differ from those described by Nvidia.


#### Structure
The drivers are written in the [Video4Linux2 (V4L2)](https://linuxtv.org/downloads/v4l-dvb-apis/) framework and have full device tree support.

Three main components are necessary for a V4L2 driver:
* Host driver: [tegra_vi2](https://github.com/InES-HPMM/linux-l4t/blob/hdmi2csi/l4t-r23-1/drivers/media/platform/tegra_vi2.c) - This driver has originally been developed by [Avionic Design](http://avionic-design.de/en/home.html) for the [Meerkat Nvidia TK1 platform](https://github.com/avionic-design/linux-l4t/tree/meerkat/l4t-r21-4) and was ported to the TX1 by the HPMM research group
* Sensor (subdevice) driver: [tc358840](https://github.com/InES-HPMM/linux-l4t/blob/hdmi2csi/l4t-r23-1/drivers/media/i2c/tc358840.c) - Based on the predecessor TC358743, this driver was developed by the HPMM research group and is getting into [Linux Media](https://lwn.net/Articles/680945/)
* Video buffer driver: [tegra_vi2_vidq](https://github.com/InES-HPMM/linux-l4t/blob/hdmi2csi/l4t-r23-1/drivers/media/platform/tegra_vi2_vidq.c) - The [videobuf2 API](https://lwn.net/Articles/447435/) is used with contiguous DMA buffers

<img src="https://cloud.githubusercontent.com/assets/19492370/15706360/759c3d12-27f3-11e6-9a85-3ea32097d5ee.jpg" alt="software_overview" width="800px;"/>

Fig.2: Hardware and software components for using HDMI2CSI with a Nvidia Jetson TX1 host processor

### Configuration

The hardware-specific device configuration is handled in the [Device Tree source file](https://github.com/InES-HPMM/linux-l4t/blob/hdmi2csi/l4t-r23-1/arch/arm64/boot/dts/tegra210-jetson-tx1-p2597-2180-a01-devkit.dts). It consists of two parts: 
* The two TC358840 subdevices as I2C nodes
```
i2c7: i2c@546c0000 {
		/* HDMI IN A (4K) */
		tc358840xbg@0f {

			...

		};

		/* HDMI IN B (Full HD) */
		tc358840xbg@1f {
			
			...

		};
};
```
* and the video interface of the TX1 (in short: VI2) with two ports
```
host1x {
		vi {
			...

			/* HDMI IN A */
			port@0 {
				...
			};

			/* HDMI IN B */
			port@2 {
				...
				};
			};
		};
};
```

## Compiling the kernel and drivers
In order to run the drivers, a Jetson TX1 development board is required. Ensure that it is flashed with the L4T version corresponding to the branch used (R23.1 or 24.1).
Instead of compiling the Kernel and drivers yourself, you can [[use our prebuilt image with L4T|l4t_prebuilt_image]].

It is necessary to replace the Kernel, Modules and device tree with those from this repository.

Create the kernel config file for the HDMI2CSI module: `make tegra21_hdmi2csi_defconfig`

A good Wiki for compiling TX1 source code (currently on R23.1/23.2) is available at: http://developer.ridgerun.com/wiki/index.php?title=Compiling_Tegra_X1_source_code

Note that for the L4T R23.1/23.2 releases the user space is in 32bit, but the Kernel in 64bit. 

With the newer release of L4T 24.1, both kernel and user space are 64bit. Therefore it seems to be necessary to compile the toolchains according to the instructions in the [Nvidia Documentation](http://developer.nvidia.com/embedded/dlc/l4t-documentation-24-1) (Getting Started -> Building the NVIDIA Kernel). If you have problems with the toolchains, consult this [forum thread](https://devtalk.nvidia.com/default/topic/936880/jetson-tx1/jetson-tx1-24-1-release-need-help-with-complier-directions-can-not-complie/).

In the end the following files need to be built:
* Kernel Image (`make Image`)
* Kernel modules (most importantly tc358840.ko) (`make modules`)
* Device Tree Blob tegra210-jetson-tx1-p2597-2180-a01-devkit-hdmi-4k.dtb (`make dtbs`)

#### Replace / Install new kernel files
After building is complete, the Kernel image, modules and device tree blob need to be replaced on the TX1. The easiest way is to connect the TX1 to the host development PC via micro-USB. This requires: a micro-USB connection to the PC and a serial console to connect to J21 (example: http://elinux.org/Jetson/TX1_Serial_Console) for interfacing with U-Boot.

* Restart the TX1  
* On the serial console: Interrupt U-Boot (this means early on in the boot process hit any key). You should get a U-Boot console like:
```
Hit any key to stop autoboot:  0
Tegra210 (P2371-2180) #
```
* Now we can use the UBoot command line interface http://www.denx.de/wiki/view/DULG/UBootCommandLineInterface
    * Enter the command `ums 0 mmc 0` 
* The TX1 will then mount its filesystem to the host development PC (possibly you have to manually mount the file system on the host PC)
* The TX1 should mount on the PC e.g. under `/media/USERNAME/1b25da0b-1e47-49bb-b5ea-ae284fddc80f` (example on Ubuntu14.04, the last string will differ based on the partitions of the TX1)
* Copy/install the kernel files you built onto the TX1
    * Replace the kernel Image (copy `arch/arm64/boot/Image` to the TX1 in `/boot/Image` (or call it differently if you want to use multiple extlinux configurations)
    * Replace the DTB (copy `arch/arm64/boot/dts/tegra210-jetson-tx1-p2597-2180-a01-devkit.dtb` to the TX1 mount path and `/boot/tegra210-jetson-tx1-p2597-2180-a01-devkit-hdmi-4k.dtb`)
    * Install the modules (using `make modules_install` and the correct `INSTALL_MOD_PATH` environment variable to the TX1 mount path) 
* After all is installed/replaced, you have to safely remove the USB device from the host PC (make sure all write operations are complete)
* As soon as the animation in the serial console is spinning again, you can abort it with Ctrl+C 
* Start the TX1 from serial console / U-Boot using command `boot`


Instead of replacing the original files, you can create a new entry in the _extlinux_ configuration file `/boot/extlinux/extlinux.conf` and choose between multiple kernels on boot.
Here you can define multiple configurations for kernel images, dtbs and kernel boot parameters. 

## Capturing HDMI video with the HDMI2CSI module
### EDID / HDMI Source
The hdmi2csi board acts as HDMI sink (with limited feature set). Every HDMI sink defines the formats (resolutions, timings,..) it supports in an EDID file. In our case the EDID (v1.3) is fixed and included in the tc358840 driver. 
Currently these formats are enabled:
* 16:9
  * 3840x2160p30
  * 1920x1080p24/25/30/50/60
  * 1280x720p30
* 64:27 ("21:9")
  * 1920x1080p29.97/30/60
  * 1280x720p29.97/30
Tested Sources:
* Nvidia Shield (1920x1080p60, 3840x2160p30)
* WD Live TV (1920x1080p60)
* GoPro Hero 4  (1920x1080p60)
* QuantumData 780B (all enabled formats)

### Load Driver
Make sure the subdevice driver is loaded:
```shell
sudo modprobe tc358840
```
The GStreamer framework is supported for video capturing. 

### Capture 1080p60 with any branch
The following command can be used to capture a HDMI input at 1080p60 plugged into the _HDMI-A_ input and display it on a display attached to the HDMI output:
```shell
gst-launch-1.0 v4l2src ! 'video/x-raw, width=1920, height=1080, framerate=60/1, format=UYVY' ! nvvidconv ! 'video/x-raw(memory:NVMM), width=1920, height=1080, framerate=60/1, format=I420' ! nvoverlaysink sync=false
```
### Capture 2160p30 with hdmi2csi/l4t-r24-1-dev-4K or hdmi2csi/l4t-r24-2.1
Capturing 2160p30 is currently only supported by the [hdmi2csi/l4t-r24-1-dev-4K](https://github.com/InES-HPMM/linux-l4t/tree/hdmi2csi/l4t-r24-1-dev-4K) and hdmi2csi/l4t-r24-2.1](https://github.com/InES-HPMM/linux-l4t/tree/hdmi2csi/l4t-r24-2.1) dev branches. It is also necessary to set the TX1 to maximum performance by running the performance script: `jetson_clocks_max.sh` from the [Nvidia Documentation](http://developer.nvidia.com/embedded/dlc/l4t-documentation-24-1). There is a script in the [Tegra Linux Driver Package R24.1 Release Notes PDF](http://developer.download.nvidia.com/embedded/L4T/r24_Release_v1.0/Docs/Tegra_Linux_Driver_Package_Release_Notes_R24.1.pdf?autho=1464348180_e6c0d91a235fa2f33b5022adae8d0dc3&file=Tegra_Linux_Driver_Package_Release_Notes_R24.1.pdf) in chapter 2.3 "Maximizing TX1 performance" which is similar.
 * [jetson_clocks_max.sh](https://github.com/InES-HPMM/tx1-scripts/blob/master/jetson_clocks_max.sh)
 * [max_perf.sh](https://github.com/InES-HPMM/tx1-scripts/blob/master/max_perf.sh)
```shell
sudo su
./jetson_clocks_max.sh
./max_perf.sh
```

Use one of the following two methods to capture 2160p30 video on the HDMI-input and display it on the HDMI output.
#### MMAP mode and hardware-accelerated path
This method is based on the (slow) method of `MMAP` for passing buffers through the pipeline. The advantage of this method is that we can use the default GStreamer version 1.2.4. But this is not the best performing method in terms of CPU usage.

This uses the MMAP io-mode (per default) and the hardware-accelerated path with the Nvidia video convert/scaler `nvvidconv` in the video memory `memory:NVMM` to write directly on top of the video buffer (using `nvoverlaysink`).
```shell
# Set display resolution to 2160p30 (if not automatically done)
export DISPLAY=:0
xrandr --output HDMI-0 --mode 3840x2160 --rate 30.0

# Launch capture pipeline
gst-launch-1.0 v4l2src device=/dev/video0 do-timestamp=true ! 'video/x-raw, width=3840, height=2160, framerate=30/1, format=UYVY' ! nvvidconv ! 'video/x-raw(memory:NVMM), width=3840, height=2160, framerate=30/1, format=I420' ! nvoverlaysink sync=false

## io-mode=2 is the default for v4l2src (MMAP method for buffer passing)
```

#### Userptr/Dmabuf mode
Alternatively we can use different modes of passing buffers through the pipeline (e.g. _Userptr_ or _Dmabuf_ mode). This method requires a current version of GStreamer (at least 1.6.0) and some patches (see [[build GStreamer manually|BuildGStreamer]] for details). This method can also be used to write to a openGL display sink, and these methods can achieve better CPU performance than `MMAP`. More information about the [io-modes is available here](https://github.com/InES-HPMM/linux-l4t/wiki/io-modes).

Some example pipelines are:
```shell
#Dmabuf
gst-launch-1.0 v4l2src io-mode=4 device=/dev/video0 do-timestamp=true ! 'video/x-raw, width=3840, height=2160, framerate=30/1, format=UYVY' ! xvimagesink sync=false
#Userptr
gst-launch-1.0 v4l2src io-mode=3 device=/dev/video0 do-timestamp=true ! 'video/x-raw, width=3840, height=2160, framerate=30/1, format=UYVY' ! xvimagesink sync=false
```


## Future Development
The performance for achieving 2160p30 video capturing varies between the different methods of buffer passing. Also there are limitations for which elements can be used with certain modes (especially with the hardware accelerated video conversion `nvvidconv`). Furthermore _Userptr_ and _Dmabuf_ modes require specific versions of GStreamer and additional workarounds to function.

The next development step is to improve usability of the different modes and hopefully allow the use of `nvvidconv` with the better performing modes.

Also the drivers in the dev-branches will be rewritten to improve readability and maintainability.

The current state of support for io-modes is described in [[Support for io-modes|io-modes]].

If you are interested in collaborating, we are happy to test out changes you made to the code or talk about possible improvements. You can contact us via email to kamm@zhaw.ch.

## Tests
Coming soon..