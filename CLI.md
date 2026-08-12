# Command-line interface

Some of the functions from `OMERO-Mousetumorpy` can be run directly from the terminal, without relying on Napari. The CLI is only available when the software is installed as a Python package.

## Run the tumor detection workflow

You can run the tumor detection workflow from the terminal on an OMERO project. Find the OMERO project ID, then run the command:

```sh
dno run <project_id>
```

## Interactive mode

You can start the CLI in interactive mode using the command:

```sh
dno interactive
```

![Interactive mode](./assets/screenshot-cli.png)

The functionalities available in this interactive mode include:

- Run detection workflow
- Upload new scans in batch
- Select a cases and download them locally (including the `rois_timeseries.tif` and `tumors_untracked.tif`)