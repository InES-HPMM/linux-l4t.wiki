## Build GStreamer manually
In order to use the `Userptr` and `Dmabuf` modes of buffer passing, we need to modify the `v4l2src` plugin. Therefore it is required to build GStreamer 1.8.0 and all its plugins by hand. The default GStreamer 1.2.4 can not be used.

This process is described for the TX1 in the _L4T_Tegra_X1_Multimedia_User_Guide_Release_24.1.pdf_ on page 22 `Build GStreamer manually`.

#### Enable Userptr and Dmabuf modes in GStreamer Plugins Good
To enable the Userptr and Dmabuf modes, apply the following patch before building the _Gstreamer Good Plugins_: [PATCH_gstreamer_enable_userptr_xvimagesink.txt](https://github.com/InES-HPMM/linux-l4t/files/302125/PATCH_gstreamer_enable_userptr_xvimagesink.txt) (the patch was created based on GStreamer version 1.8.0).

#### Using the manually built GStreamer version
When executing a GStreamer pipeline that should use the manually built version of GStreamer, export the following environment variables first:
```shell
export LD_LIBRARY_PATH=/YOURPATH/gst_1.8.0/out/lib/
export PATH=/home/ubuntu/build/gst_1.8.0/out/bin/:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
export GST_PLUGIN_PATH=$LD_LIBRARY_PATH
```