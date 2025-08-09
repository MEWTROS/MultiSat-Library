# MultiSat Library Documentation

## Overview

**MultiSat** is a Python library designed for preprocessing, converting, harmonizing, and analyzing satellite images from multiple sources such as Landsat and Sentinel. It simplifies the preparation of satellite data for use in climate models, machine learning pipelines, and remote sensing analysis.

This documentation provides a complete breakdown of all modules, functions, and their parameters, including usage examples.

---

## Installation

### Requirements

Before installing MultiSat, ensure that the following dependencies are installed:

* Python 3.9+
* GDAL (via wheel or conda)
* rasterio
* numpy
* scikit-image
* matplotlib

To install dependencies:

```bash
pip install rasterio numpy scikit-image matplotlib
```

Ensure GDAL is installed before installing this package:

```bash
pip install path/to/GDAL​-3.x.x​-cp39​-cp39​-win_amd64.whl
```

Then, install MultiSat:

```bash
pip install multisat
```

### Local Installation

If cloning from source:

```bash
git clone https://github.com/yourusername/multisat.git
cd multisat
pip install -e .
```

---

## Project Structure

```
multisat/
├── converter.py
├── harmonizer.py
├── resampler.py
├── utils.py
setup.py
README.md
LICENSE
```

---

## Module Index

* `converter.py`: Conversion utilities (e.g., JP2/HDF/SAFE to GeoTIFF, band stacking)
* `harmonizer.py`: Normalization, histogram matching, cloud masking, band reordering
* `resampler.py`: Spatial resolution matching between satellite images
* `utils.py`: Visualization, metadata extraction, NDVI computation

---

# Module: `multisat.converter`

This module provides functionality for converting and stacking satellite image files from various formats (JP2, HDF, SAFE) into a standardized GeoTIFF format. It also allows stacking of multiple bands into a single multiband raster.

---

## Function Documentation

### `get_format(file_path)`

Detects the file format of the given input path.

**Parameters:**

* `file_path` (str): Path to the input file.

**Returns:**

* `str`: One of "JP2", "GeoTIFF", "HDF", "SAFE", or "UNKNOWN".

**Description:**
This utility function helps determine the input file format so that the appropriate conversion method can be used.

---

### `convert_jp2_to_geotiff(input_path, output_path)`

Converts JPEG2000 (.jp2) image to GeoTIFF using GDAL.

**Parameters:**

* `input_path` (str): Path to the JP2 file.
* `output_path` (str): Path where the GeoTIFF will be saved.

**Returns:**

* None

**Example:**

```python
convert_jp2_to_geotiff("image.jp2", "output.tif")
```

---

### `convert_hdf_to_geotiff(input_path, output_dir)`

Converts HDF or NetCDF files to individual GeoTIFF bands.

**Parameters:**

* `input_path` (str): Path to the HDF or NetCDF file.
* `output_dir` (str): Directory to store the output TIFF bands.

**Returns:**

* `list`: List of paths to the generated TIFF files.

**Raises:**

* Exception if the file cannot be opened.

---

### `extract_safe_bands(safe_dir, output_dir, band_ids=["B02", "B03", "B04", "B08"])`

Extracts specific bands from Sentinel-2 `.SAFE` directories.

**Parameters:**

* `safe_dir` (str): Path to the `.SAFE` folder.
* `output_dir` (str): Destination folder for the extracted bands.
* `band_ids` (list): List of Sentinel band IDs to extract. Defaults to B02, B03, B04, B08.

**Returns:**

* `list`: Paths to the extracted TIFF bands.

**Notes:**
Only the first matching `.jp2` file per band is extracted. Warnings are printed if bands are missing.

---

### `convert_any_to_geotiff(input_path, output_dir)`

Detects format of the input and converts it to GeoTIFF accordingly.

**Parameters:**

* `input_path` (str): Path to the input satellite file.
* `output_dir` (str): Output directory to store the converted files.

**Returns:**

* `list`: Paths to the generated GeoTIFF files.

**Raises:**

* `ValueError` if the format is not supported.

**Example:**

```python
files = convert_any_to_geotiff("S2.SAFE", "out_folder")
```

---

### `stack_bands(band_paths, output_path)`

Stacks multiple single-band TIFF files into one multiband GeoTIFF.

**Parameters:**

* `band_paths` (list): Paths to the TIFF files (must be same size and projection).
* `output_path` (str): Destination path for the stacked image.

**Returns:**

* None

**Example:**

```python
stack_bands(["B02.tif", "B03.tif", "B04.tif"], "stacked_RGB.tif")
```

**Output:**
A multiband GeoTIFF containing the stacked bands (e.g., RGB in one file).

---

## Example Workflow

```python
from multisat.converter import convert_any_to_geotiff, stack_bands

# Convert Sentinel SAFE folder to GeoTIFF
converted_paths = convert_any_to_geotiff("data/S2.SAFE", "output")

# Stack RGB bands into one image
stack_bands(converted_paths, "output/stacked_RGB.tif")
```

---

# Module: `multisat.harmonizer`

This module provides functions to normalize, match, and harmonize multi-band satellite images, making them more consistent across sensors like Sentinel and Landsat. It also includes basic cloud masking.

---

## Function Documentation

### `normalize_image(image_path, output_path, mode="0-1")`

Normalizes the pixel values of each band in a GeoTIFF image.

**Parameters:**

* `image_path` (str): Path to the input GeoTIFF.
* `output_path` (str): Path where the normalized image will be saved.
* `mode` (str): Normalization range, either "0-1" or "0-255".

**Returns:**

* None

**Description:**
Each band is scaled based on its minimum and maximum value. The result is saved as a new GeoTIFF. This is useful for visualization and standardizing input for models.

---

### `match_histogram(source_path, reference_path, output_path)`

Matches the histogram of the source image to a reference image.

**Parameters:**

* `source_path` (str): Path to the image whose histogram is to be adjusted.
* `reference_path` (str): Path to the reference image.
* `output_path` (str): Path where the adjusted image will be saved.

**Returns:**

* None

**Description:**
Ensures that the source image has a similar pixel value distribution to the reference image. This harmonizes data from different sensors or acquisitions.

---

### `harmonize_bands(image_path, satellite_type, output_path)`

Reorders or selects bands to match a standard RGB template.

**Parameters:**

* `image_path` (str): Path to the input multiband GeoTIFF.
* `satellite_type` (str): Either 'sentinel' or 'landsat'.
* `output_path` (str): Path to the harmonized output image.

**Returns:**

* None

**Description:**
Ensures that the image bands are in standard RGB order. For Sentinel, uses B04, B03, B02. For Landsat, assumes bands are already RGB.

---

### `apply_basic_cloud_mask(image_path, output_path, threshold=200)`

Applies a basic brightness-based mask to remove clouds.

**Parameters:**

* `image_path` (str): Path to the RGB image.
* `output_path` (str): Path where the masked image will be saved.
* `threshold` (int): Pixel brightness above which values are masked.

**Returns:**

* None

**Description:**
Assumes clouds are brighter than land features. Computes average brightness and masks pixels above a threshold. Very simple but effective for basic use cases.

**Example:**

```python
apply_basic_cloud_mask("stacked_RGB.tif", "cloudmasked.tif", threshold=180)
```

---

# Module: `multisat.resampler`

This module provides utilities to resample satellite images either to a specific resolution or to match the spatial characteristics of a reference image. Resampling is essential when fusing data from different sensors or preparing inputs for machine learning models.

---

## Function Documentation

### `_get_resampling_method(method)`

Internal utility to fetch the appropriate `rasterio.enums.Resampling` method.

**Parameters:**

* `method` (str): Method name. Can be 'nearest', 'bilinear', or 'cubic'.

**Returns:**

* `rasterio.enums.Resampling`: The corresponding resampling method.

**Default:**

* Defaults to `bilinear` if an invalid or unsupported method is provided.

---

### `match_resolution(input_path, output_path, target_resolution, method='bilinear')`

Resamples a single image to a specified target resolution.

**Parameters:**

* `input_path` (str): Path to the input raster file.
* `output_path` (str): Path to save the resampled raster.
* `target_resolution` (float): Desired resolution (e.g., in meters).
* `method` (str): Resampling method: 'nearest', 'bilinear', or 'cubic'.

**Returns:**

* None

**Description:**
The function computes new dimensions and transformation matrix for the raster, then applies the specified resampling method and writes the output.

**Example:**

```python
match_resolution("landsat.tif", "landsat_resampled.tif", 10.0, method="cubic")
```

---

### `resample_to_match(source_path, reference_path, output_path, method='bilinear')`

Resamples a source image so that it matches the resolution, extent, and projection of a reference image.

**Parameters:**

* `source_path` (str): Path to the image to resample.
* `reference_path` (str): Path to the image whose parameters will be matched.
* `output_path` (str): Path to save the resampled image.
* `method` (str): Resampling method.

**Returns:**

* None

**Description:**
Ensures consistent alignment between source and reference data, which is critical for image stacking, overlay, or machine learning.

**Example:**

```python
resample_to_match("sentinel.tif", "landsat_ref.tif", "sentinel_matched.tif")
```

---

# Module: `multisat.utils`

This module provides helper functions to extract metadata, visualize images, calculate NDVI, and print band-level statistics.

---

## Function Documentation

### `get_image_metadata(image_path)`

Extracts and returns metadata of a GeoTIFF image.

**Parameters:**

* `image_path` (str): Path to the GeoTIFF file.

**Returns:**

* `dict`: Metadata dictionary including CRS, resolution, dimensions, bounds, band count, data type, and driver.

---

### `detect_satellite_type(image_path)`

Tries to guess the satellite type from resolution and band count.

**Parameters:**

* `image_path` (str): Path to the GeoTIFF file.

**Returns:**

* `str`: Satellite type guess (e.g., 'Sentinel-2', 'Landsat', 'High-res', or 'Unknown').

---

### `plot_bands(image_path, bands=[1, 2, 3], title="Image", stretch=True)`

Displays the selected bands (usually RGB) as a matplotlib image.

**Parameters:**

* `image_path` (str): GeoTIFF path.
* `bands` (list): List of band indices to display.
* `title` (str): Title for the plot.
* `stretch` (bool): Whether to normalize the pixel values for display.

**Returns:**

* None (displays the image using `matplotlib.pyplot`)

---

### `calculate_ndvi(image_path, red_band=3, nir_band=4, output_path=None)`

Computes NDVI = (NIR - Red) / (NIR + Red)

**Parameters:**

* `image_path` (str): Input multiband GeoTIFF.
* `red_band` (int): Red band index (1-based).
* `nir_band` (int): NIR band index (1-based).
* `output_path` (str): If provided, saves NDVI image to file.

**Returns:**

* `np.ndarray`: NDVI values clipped to \[-1, 1]

**Notes:**
The output can be used for vegetation monitoring and related applications.

---

### `print_band_stats(image_path)`

Prints min, max, mean, and std dev for each band in the image.

**Parameters:**

* `image_path` (str): Path to the GeoTIFF.

**Returns:**

* None (prints to stdout)

**Example Output:**

```
Band 1: min=0.00, max=255.00, mean=127.32, std=40.28
Band 2: min=5.00, max=250.00, mean=140.12, std=32.18
...
```

---
