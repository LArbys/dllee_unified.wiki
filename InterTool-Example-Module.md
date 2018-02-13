## Example Module

```
https://github.com/LArbys/LLCVProcessor/tree/develop/InterTool/Sel/Example
```

An example for how to perform simple object manipulation in the InterTool framework. 

0. Build the LLCVProcessor framework

1. Navigate to `mac/example_data/` and copy the 5 files to your local area. This is a single event which contains the following objects:
* SSNet file -- larcv data products for the ADC image, cosmic tagged image, and the SSNet image
* PGraph file -- larcv data products for reconstructed vertex, and particle cluster
* Shower file -- larlite data products for the reconstructed vertex, pf particle, shower, clusters, hits.
* Track file -- larlite data products for the reconstructed vertex, and tracks.
* Op file -- larlite data products for the reconstructed flash.

2. This module performs the following sequence:
* Get the `cv::Mat` and `larcv::Image2D` image as 400x400 crop around the reconstructed vertex location.
* Threshold the image 10 pixel value and above to 255 and convert the greyscale image to color
* Loop over the reconstructed tracks and project the 3D point onto the cropped image, print out the pixel value from the `larcv::Image2D`
* Color the pixel value in the `cv::Mat` image red
* Save the image to disk

In the `mac` directory:

```
python inter_example.py

SSNET_FILE = str(sys.argv[1])
VTX_FILE   = str(sys.argv[2])
FLASH_FILE = str(sys.argv[3])
SHR_FILE   = str(sys.argv[4])
TRK_FILE   = str(sys.argv[5])
INTER_FILE = str(sys.argv[6])
OUT_DIR    = str(sys.argv[7])
```

Execute as:

```
python inter_example.py example_data/ssnet_Run005154-SubRun000071-Event003556.root example_data/pgraph_Run005154-SubRun000071-Event003556.root example_data/op_Run005154-SubRun000071-Event003556.root example_data/shower_Run005154-SubRun000071-Event003556.root example_data/track_Run005154-SubRun000071-Event003556.root "" .
```

I leave the `INTER_FILE` blank since we don't have it. This will produce

```
plane_img_0_0.png
plane_img_0_1.png
plane_img_0_2.png
plane_img_1_0.png
plane_img_1_1.png
plane_img_1_2.png
plane_img_2_0.png
plane_img_2_1.png
plane_img_2_2.png
```
The result `plane_img_0_*.png` is shown below:

<img align="center" width="40%" height="40%" src="https://www.nevis.columbia.edu/~vgenty/public/plane_img_0_0.png">
<img align="center" width="40%" height="40%" src="https://www.nevis.columbia.edu/~vgenty/public/plane_img_0_1.png">
<img align="center" width="40%" height="40%" src="https://www.nevis.columbia.edu/~vgenty/public/plane_img_0_2.png">
