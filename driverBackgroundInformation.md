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