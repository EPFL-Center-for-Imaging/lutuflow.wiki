# Command-line interface

Some of the functions from `LuTuFlow` can be run directly from the terminal, without relying on Napari. The CLI is only available when the software is installed as a Python package.

## OMERO

You can run LuTuFlow in batch and interact with OMERO projects. For more details, see `lutuflow omero --help`.

### Run the tumor detection workflow on an OMERO project

You can run the tumor detection workflow from the terminal on an OMERO project. Find the OMERO project ID, then run the command:

```sh
lutuflow omero run <project_id>
```

### Interact with OMERO projects via the LuTuFlow CLI

You can start the CLI in interactive mode using the command:

```sh
lutuflow omero interactive
```

![Interactive mode](./assets/screenshot-cli.png)

The functionalities available in this interactive mode include:

- Run detection workflow
- Upload new scans in batch
- Select a cases and download them locally (including the `rois_timeseries.tif` and `tumors_untracked.tif`)

## Crop

Run a [YoloV8](https://docs.ultralytics.com/) model to segment the lungs cavity and crop the image around the lungs.

```sh
lutuflow crop <image_file> <out_dir>
```

For more details, see `lutuflow crop --help`.

## Predict

Run a [nnUNet](https://github.com/MIC-DKFZ/nnUNet) model to segment tumor nodules.

```sh
lutuflow predict <image_file> <out_dir>
```

For more details, see `lutuflow predict --help`.

## Combine

Combine several 3D images (ZYX) into a single 4D image (TZYX).  

```sh
lutuflow combine <image_1> <image_2> <image_3> <out_dir>
```

For more details, see `lutuflow combine --help`.

## Track

Track tumor nodules across a 4D mask (TZYX) time series using [laptrack](https://github.com/yfukai/laptrack).

```sh
lutuflow track <tumors_file> <image_file> <lungs_file> <out_dir>
```

For more details, see `lutuflow track --help`.

## Serve

```sh
lutuflow serve --port 8000
```

Create an [Imaging Server Kit](https://github.com/Imaging-Server-Kit/imaging-server-kit) server to use LuTuFlow functions remotely.

For more details, see `lutuflow serve --help`.