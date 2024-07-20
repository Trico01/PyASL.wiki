## asltbx_pipeline

Executes a complete ASL processing pipeline, including steps such as reading data descriptions, resetting orientations, realigning, coregistering, smoothing, creating masks, and performing perfusion subtraction.

```python
asltbx_pipeline(
    root: str,
    smooth_fwhm=[6, 6, 6],
    QuantFlag=1,
    M0wmcsf=None,
    TE=None,
    labeff=None,
    MaskFlag=True,
    MeanFlag=True,
    BOLDFlag=False,
    PerfFlag=False,
    SubtractionType=0,
    SubtrationOrder=1,
    Timeshift=0.5,
)
```

**Parameters:**

- `root` (str): The root directory of the dataset.
- `smooth_fwhm` (list of int, optional): The full-width half-maximum (FWHM) smoothing parameters for the smoothing step. Defaults to `[6, 6, 6]`.
- `QuantFlag` (int, optional): Flag for quantification using a unique M0 value. 0 means using M0 map for quantification. 1 means using mean CSF M0 value. 2 means using mean WM M0 value. Defaults to `1`.
- `M0wmcsf` (optional): Mean M0 value in WM or CSF. Must be provided when using unique M0 value for quantification. Defaults to `None`.
- `TE` (optional): Echo time. Must be provided when using unique M0 value for quantification. Defaults to `None`.
- `labeff` (optional): Label efficiency. If not provided, defaults to 0.95 (PASL), 0.68 (CASL), 0.82 (pCASL).
- `MaskFlag` (bool, optional): Flag indicating whether perfusion images will be masked or not. Defaults to `True`.
- `MeanFlag` (bool, optional): Flag to compute mean images. Defaults to `True`.
- `BOLDFlag` (bool, optional): Flag to extract pseudo BOLD images. Defaults to `False`.
- `PerfFlag` (bool, optional): Flag to save the perfusion difference images. Defaults to `False`.
- `SubtractionType` (int, optional): Type of subtraction for perfusion calculation. 0: simple subtraction; 1: surround subtraction; 2: sinc subtractioin. Defaults to `0`.
- `SubtrationOrder` (int, optional): Order of subtraction for perfusion calculation. 1: control-label; 0: label-control. Defaults to `1`.
- `Timeshift` (float, optional): A value between 0 and 1 to shift the labeled image forward or backward; only valid for sinc interpolation. Defaults to `0.5`.



## read_data_description

Reads the data description file from the specified root directory. This function ensures that the necessary data description is available for further processing steps.

```python
read_data_description(root)
```

**Parameters:**

- `root` (str): The root directory of the dataset.

**Returns:**

- `data_descrip` (dict): A dictionary containing the data description read from the `data_description.json` file.

**Raises:**

- `ValueError`: If the `data_description.json` file is not found in the specified root directory.
- `ValueError`: If the `data_description.json` file cannot be decoded due to JSON formatting issues.



## load_img

Loads an MRI image using the specified file path. This function ensures that any NaN values in the image data are replaced with zeros.

```python
load_img(P)
```

**Parameters:**

- `P` (str): The file path to the MRI image.

**Returns:**

- `V` (Nifti1Image): The loaded NIfTI image object.
- `data` (numpy.ndarray): The image data as a NumPy array with NaN values replaced by zeros.



## img_reset_orientation

Resets the orientation of a given image by updating its affine matrix and saves the reoriented image to a specified target path.

```python
img_reset_orientation(source_path: str, target_path: str)
```

**Parameters:**

- `source_path` (str): The file path of the source image to be reoriented.
- `target_path` (str): The file path where the reoriented image will be saved.

**Outputs:**

Orientation-reset image will be stored in `target_path`.



## reset_orientation

Resets the orientation of ASL, M0, and anatomical images based on the provided data description dictionary.

```python
reset_orientation(data_descrip: dict)
```

**Parameters:**

- `data_descrip` (dict): A dictionary containing information about the images, including their paths and types.

**Raises:**

- `ValueError`: If structural images (`anat`) are missing.



## realign

Realigns ASL data based on the provided data description dictionary.

```python
realign(data_descrip: dict)
```

**Parameters:**

- `data_descrip` (dict): A dictionary containing information about the images, including their paths and types.

**Outputs:**

Saves realigned files `r<asl_file>.nii` and mean image `mean_<asl_file>.nii` to their corresponding `derivatives` directories.



## coregister

Coregisters ASL, mean ASL, and M0 images to anatomical images based on the provided data description dictionary.

```python
coregister(data_descrip: dict)
```

**Parameters:**

- `data_descrip` (dict): A dictionary containing information about the images, including their paths and types.

**Outputs:**

Saves the coregistered ASL (with prefix `rr`), mean ASL (with prefix `rmean`), and M0 images (with prefix `r`) to their corresponding `derivatives` directories.



## smooth

Applies smoothing to ASL, mean ASL, and M0 images based on the provided data description dictionary and specified full-width half-maximum (FWHM) parameters.

```python
smooth(data_descrip: dict, fwhm: list)
```

**Parameters:**

- `data_descrip` (dict): A dictionary containing information about the images, including their paths and types.
- `fwhm` (list of int): The FWHM smoothing parameters for the smoothing step.

**Outputs:**

Saves the smoothed ASL (with prefix `srr`), mean ASL (with prefix `srmean`), and M0 images (with prefix `sr`) to their corresponding `derivatives` directories.



## create_mask

Creates a mask for ASL images based on a threshold of the mean ASL image.

```python
create_mask(data_descrip: dict)
```

**Parameters:**

- `data_descrip` (dict): A dictionary containing information about the images, including their paths and types.

**Outputs:**

Creates a binary mask image for each ASL file and saves it to the `derivatives` directory with the suffix `_mask_perf_cbf.nii`.



## sinc_interpVec

Performs sinc interpolation on a given 2D array along the specified interpolation points.

```python
sinc_interpVec(x: np.ndarray, u: float)
```

**Parameters:**

- `x` (np.ndarray): A 2D array of shape `(dim, lenx)` where `dim` is the number of dimensions and `lenx` is the length of each dimension.
- `u` (float): The interpolation point, which will be applied to each dimension.

**Returns:**

- `y` (np.ndarray): A 1D array of interpolated values for each dimension.



## perf_subtract

Performs perfusion subtraction on ASL images and calculates various quantitative maps based on the provided parameters.

```python
perf_subtract(
    data_descrip: dict,
    QuantFlag: int,
    M0wmcsf: float,
    TE: float,
    labeff: float,
    MaskFlag: bool,
    MeanFlag: bool,
    BOLDFlag: bool,
    PerfFlag: bool,
    SubtractionType: int,
    SubtrationOrder: int,
    Timeshift: float,
)
```

**Parameters:**

- `data_descrip` (dict): A dictionary containing information about the images, including their paths and types.
- Other parameters can be found under `asltbx_pipeline`.

**Outputs:**

Saves various quantitative maps, including CBF, BOLD, and perfusion images, to the specified paths under the `derivatives` directory. Additionally, saves global signal values to text files.
