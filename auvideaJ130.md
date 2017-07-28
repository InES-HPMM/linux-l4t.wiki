## General Information
 * For general Information about using HDMI input: [see HDMI2CSI](https://github.com/InES-HPMM/linux-l4t/wiki/hdmi2csi#the-hdmi2csi-module)
 * The driver for the J130 Board is the same as for the HDMI2CSI adapter board, but a change in the device tree is required
   * Download the source from the branch: [l4t-r24-2.1-auvideaj130](https://github.com/InES-HPMM/linux-l4t/tree/hdmi2csi/l4t-r24-2.1-auvideaj130)
     * Build instructions see [Kernel compilation](https://github.com/InES-HPMM/linux-l4t/wiki/customKernelCompilation)
    * There is no pre-built image with the HDMI driver for this board


## Enable Interrupt for Input J17 (HDMI-2)
To enable the interrupt for HDMI-2 an additional connection is required:

![Connect Interrupt](https://cloud.githubusercontent.com/assets/19553922/26251600/18f06b1c-3cae-11e7-9aaf-6a659fdbda40.png)

## Capturing Video
For the pipelines refer to this page: [[Capturing HDMI|hdmi2csi#capturing-hdmi-video-with-the-hdmi2csi-module]]

**Note that the `device=` parameter of v4l2src for the Auvidea J130 are different:**

 `/dev/video0` selects HDMI-In A (maximum resolution 1080p60)

 `/dev/video1` selects HDMI-In B (maximum resolution 2160p30)

