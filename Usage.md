# LuTuFlow - Napari | User guide

This page will take you through the different functionalities offered by the LuTuFlow Napari plugin.

## Getting started

From the command-line, start Napari:

```
napari
```

Then, access the plugin's functionality in Napari via the menu `Plugins > LuTuFlow`. Several tools are available:

- `OMERO interface`: Interface to use LuTuFlow with OMERO. Refer to the [documentation](https://github.com/EPFL-Center-for-Imaging/lutuflow/wiki) for more details.
- `LuTuFlow`: Run individual workflow steps:
  - `1. Crop original scans`: Automatically crop 3D CT scans around the lungs ROI.
  - `2. Segment tumors`: Segments tumor nodules in a CT scan image of the lungs ROI.
  - `3. Combine CT scans`: Create a 4D time series (TZYX) from CT images.
  - `3. Combine tumor masks`: Create a 4D time series (TZYX) from tumor masks.
  - `4. Track tumors`: Tracks tumors in a 4D tumor masks series.
  - `5. Save tracking table`: Save tracking results as a CSV file.
- `Color picker`: Display a segmentation mask in a chosen color.
- `Manual cropping`: Crop CT scans by setting limits in the X, Y and Z directions.
- `Convert to tracks`: Displays tracks from a segmentation mask layer.
- `Data table`: Display tumor labels and volumes in a table.
- `Remove objects`: Remove individual tumors by clicking on them in the viewer.

#### Sample images

We provide two sample images under `File > Open Sample > LuTuFlow` to test the package's functionality:

- **Mouse lung CT scan**: An example CT scan, in its original size (shape: (512, 512, 512)). This image can be used to test the steps `1. Crop original scans` followed by `2. Segment tumors`.
- **Lung ROI series (TZYX)**: An example of 5 concatenated scans, after ROI extraction (shape: (5, 262, 349, 330)). This image can be used to test the steps `2. Segment tumors` followed by `4. Track tumors` and `5. Save tracking table`.
