# data_import
The primary function of the `data_import` module is to convert input Analyze or NIFTI data to the ASL-BIDS format. It also generates a `data_description.json` file, which stores the necessary information for further processing.



## How to run the data_import module
### Prerequisites
First, we need a dataset structured as follows:
```
ExampleStudy/
  rawdata/
      sub001/
        ses1/
          anat/
            sub001_ses1_t1w.hdr
            sub001_ses1_t1w.img
          perf/
            sub001_ses1_run1.hdr
            sub001_ses1_run1.img
            sub001_ses1_run2.hdr
            sub001_ses1_run2.img
            sub001_ses1_M0.hdr
            sub001_ses1_M0.img
        ses2/
          ...
      sub002/
        ...
```
The images can be in Analyze or NIFTI format. The directory must include `rawdata` and `perf` folders. The `anat` folder is optional. The file name of the M0 scan must contain `M0` to identify itself. All other folders can be renamed freely. 
### Parameters
Then, we need a JSON file to include some parameters:
> Please refer to the **JSON Parameters** section below for a detailed description of all possible input parameters.
```json
{
    "anat": {
        "Manufacturer": "Siemens",
        "ManufacturersModelName": "Prisma",
        "MagneticFieldStrength": 3.0,
        "RepetitionTime": 4380,
        "EchoTime": 20.4,
        "FlipAngle": 90
    },
    "M0": {
        "Manufacturer": "Siemens",
        "ManufacturersModelName": "Prisma",
        "MagneticFieldStrength": 3.0,
        "RepetitionTime": 4380,
        "EchoTime": 20.4,
        "FlipAngle": 90
    },
    "ASL": {
        "Manufacturer": "Siemens",
        "ManufacturersModelName": "Prisma",
        "MagneticFieldStrength": 3.0,
        "RepetitionTime": 4380,
        "EchoTime": 20.4,
        "FlipAngle": 90,
        "ArterialSpinLabelingType": "pCASL",
        "PostLabelingDelay": 2000,
        "LabelingDuration": 1800,
        "M0Type": "Separate",
        "MRAcquisitionType": "3D",
        "BackgroundSuppression": true,
        "BackgroundSuppressionNumberPulses": 2,
        "BackgroundSuppressionPulseTime": [
            1000,
            1000
        ],
        "BackgroundSuppressionEfficiency": 0.93,
        "InversionEfficiency": 0.85,
        "LabelControl": true,
        "SingleDelay": true
    }
}
```
### Conversion
Then we can convert the directory to ASL-BIDS format by running the following code:
```python
from pyasl.data_import import load_data

load_data("path-to-your-dataset/ExampleStudy", "path-to-your-jsonfile/example_parameters.json", convert=True)
```
After running the conversion, the original dataset will be stored as `rawdata_user` and the converted version will look like this:
```
ExampleStudy/
  rawdata/
      sub001/
        ses1/
          anat/
            sub001_ses1_t1w.nii
            sub001_ses1_t1w.json
          perf/
            sub001_ses1_run1.nii
            sub001_ses1_run1.json
            sub001_ses1_run1_aslcontext.tsv
            sub001_ses1_run2.nii
            sub001_ses1_run2.json
            sub001_ses1_run2_aslcontext.tsv
            sub001_ses1_M0.nii
            sub001_ses1_M0.json
        ses2/
          ...
      sub002/
        ...
```
All images are converted to NIFTI format. JSON and TSV sidecars are added. A `data_description.json` file is also generated under `path-to-your-dataset/ExampleStudy` to store some basic information about the dataset.
### Loading
If you already have a ASL-BIDS dataset and do not wish to convert it again, you can load the data and generate the `data_description.json` file by running the following code:
```python
load_data("path-to-your-dataset/ExampleStudy", None, convert=False)
```



## JSON parameters

| Name | Description | Defaults |
|----------|----------|----------|
| Manufacturer | Manufacturer | Required |
| ManufacturersModelName | Manufacturers model name | Required |
| MagneticFieldStrength | Magnetic field strength | Required |
| RepetitionTime | Repetition time (ms) | Required |
| EchoTime | Echo time (ms) | Required |
| FlipAngle | Flip angle (degree) | Required |
| ArterialSpinLabelingType | `pCASL`, `CASL`, or `PASL` | Required |
| PostLabelingDelay | A value (ms) for single-delay data when `M0Type` is not `Included`; Otherwise should be a vector containing corresponding PLDs for control/label pairs and 0 for M0 scan | Optional, required when `ArterialSpinLabelingType`=`pCASL` or `CASL` |
| LabelingDuration | Labeling duration (ms) | Optional, required when `ArterialSpinLabelingType`=`pCASL` or `CASL` |
| TI | Inversion time (ms). A value for single-delay data when `M0Type` is not `Included`; Otherwise should be a vector containing corresponding TIs for control/label pairs and 0 for M0 scan | Optional, required when `ArterialSpinLabelingType`=`PASL` |
| TI1 | Inverstion time 1 (ms) | Optional, required when `ArterialSpinLabelingType`=`PASL` |
| Looklocker | Flip angle of looklocker acquisition (degree) | Optional, required when using mutli-delay PASL |
| M0Type | `Separate` means there is a separate M0 file in the `perf` folder; `Included` means that the M0 scan is included in the ASL image file; `Estimate` means there is no M0 scan | Required |
| MRAcquisitionType | `2D` or `3D` | Required |
| SliceDuration | For multi-slice 2D acquisition, the time interval between excitations of adjacent slices (ms) | Optional, required when `MRAcquisitionType`=`2D`|
| BackgroundSuppression | `True` or `False` | Required |
| BackgroundSuppressionNumberPulses | Background suppression number of pulses | Optional, required when `BackgroundSuppression`=`True` |
| BackgroundSuppressionPulseTime | Vector containing timing (ms) of the background suppression pulses | Optional, required when `BackgroundSuppression`=`True` |
| BackgroundSuppressionEfficiency | Background suppression efficiency | Optional, required when `BackgroundSuppression`=`True` |
| InversionEfficiency | Inversion efficiency | Required |
| LabelControl | `True` for label-control pair in ASL image, `False` for control-label pair in ASL image | Required |
| SingleDelay | `True` for single-delay data, `False` for multi-delay data | Required |



# asl_mricloud

After loading the dataset, run this code to process the ASL images using [ASL_MRICloud](https://doi.org/10.1002/nbm.4051):

```python
mricloud_pipeline(root, flag_t1, t1_tissue, t1_blood, part_coef)
```

This function can calculate CBF (and ATT) maps from single- or multi-delay, pCASL or PASL data. If T1-MultiAtlas result is provided, it can coregister CBF (and ATT) maps to T1-anatomical image, and apply brain parcellation to calculate ROI CBF. All processed images are stored in `derivatives` folder under `root`. 

To conduct T1 multi-atlas analysis, please go to [MRICloud](https://braingps.mricloud.org/) website and run Segmentation-T1MultiAtlas for all structural images. Then unzip the result folder, move corresponding folders (`output` for T1-MultiAtlas or `targetx` for T1-MultiAtlas Batch) to `derivatives/subject/session/anat`, which is generated in `data_import`.

The input parameters are as follows: 

- `root` (str): The root directory of the dataset.
- `flag_t1` (bool): Flag indicates whether to apply multi-atlas analysis.
- `t1_tissue` (float): T1 relaxation time of the tissue.
- `t1_blood` (float): T1 relaxation time of the blood.
- `part_coef` (float): Partition coefficient.



# asltbx

After loading the dataset, run this code to process the ASL images using [ASL_tbx](https://www.cfn.upenn.edu/zewang/ASLtbx.php):

```python
asltbx_pipeline(
    root,
    smooth_fwhm,
    mask_thres,
    QuantFlag,
    M0wmcsf,
    MaskFlag,
    MeanFlag,
    BOLDFlag,
    PerfFlag,
    SubtractionType,
    SubtrationOrder,
    Timeshift,
)
```

This function can calculate CBF maps from single-delay pCASL, CASL, and PASL data. All processed images are stored in `derivatives` folder under `root`. The input parameters are as follows:

- `root` (str): The root directory of the dataset.
- `smooth_fwhm` (list of int, optional): The full-width half-maximum (FWHM) smoothing parameters for the smoothing step. Defaults to `[6, 6, 6]`.
- `mask_thres` (float, optional): The coefficient for thresholding to calculate the brain mask.
- `QuantFlag` (int, optional): Flag for quantification using a unique M0 value. 0 means using M0 map for quantification. 1 means using mean CSF M0 value. 2 means using mean WM M0 value. Defaults to `1`.
- `M0wmcsf` (optional): Mean M0 value in WM or CSF. Must be provided when using unique M0 value for quantification. Defaults to `None`.
- `MaskFlag` (bool, optional): Flag indicating whether perfusion images will be masked or not. Defaults to `True`.
- `MeanFlag` (bool, optional): Flag to compute mean images. Defaults to `True`.
- `BOLDFlag` (bool, optional): Flag to extract pseudo BOLD images. Defaults to `False`.
- `PerfFlag` (bool, optional): Flag to save the perfusion difference images. Defaults to `False`.
- `SubtractionType` (int, optional): Type of subtraction for perfusion calculation. 0: simple subtraction; 1: surround subtraction; 2: sinc subtractioin. Defaults to `0`.
- `SubtrationOrder` (int, optional): Order of subtraction for perfusion calculation. 1: control-label; 0: label-control. Defaults to `1`.
- `Timeshift` (float, optional): A value between 0 and 1 to shift the labeled image forward or backward; only valid for sinc interpolation. Defaults to `0.5`.



# dlasl

This function is used to denoise the CBF maps using the [DLASL](https://doi.org/10.1002/jmri.27984) model.

```python
dlasl_pipeline(root, model_selection, pattern)
```

To use this function, you must have CBF maps (3D or 4D, names matching the `pattern` string) and c1-c3 segmentation images (names containing `c1`, `c2`, or `c3`). They should be located in the perf folders under `derivatives`. This function requires tensorflow version 2.0.0-2.14.0, can be run with only CPU resource. The denoised CBF images are saved in the same directory as the original files, prefixed with `denoised_`.

The input parameters are as follows:

- `root` (str): The root directory where the dataset is located.
- `model_selection` (int, optional): Selector for the neural network model. `0` selects a model trained on young healthy adults' PCASL data, `1` selects a model fine-tuned on PASL data of normal controls and Alzheimer's disease groups. Default is `1`.
- `pattern` (str, optional): Regular expression pattern to match the filenames of CBF images. Default is `.*_CBF\.(nii|nii\.gz)$`.



# oxford_asl

After loading the dataset, run this code to process the ASL images using [Oxford_ASL](https://asl-docs.readthedocs.io/en/latest/oxford_asl.html):

```python
run_oxford_asl(
    root,
    useStructural,
    useCalibration,
    cmethod,
    wp,
    mc,
    bat,
    t1,
    t1b,
    sliceband,
)
```

This function can calculate CBF maps with optional structural image registration and optional M0 image calibration. Output folders are stored in each session under `derivatives`.

The input parameters are as follows:

- `root` (str): The root directory where the dataset is located.
- `useStructural` (bool, optional): If `True`, uses structural images for processing. Default is `False`.
- `useCalibration` (bool, optional): If `True`, includes calibration in the processing steps. Default is `False`.
- `cmethod` (str, optional): Calibration method, either `"voxel"` or `"single"`. Default is `"voxel"`.
- `wp` (bool, optional): If `True`, do analysis in 'White Paper Mode'. Default is `False`.
- `mc` (bool, optional): If `True`, applies motion correction. Default is `False`.
- `bat` (str, optional): Bolus arrival time.
- `t1` (str, optional): T1 value of tissue.
- `t1b` (str, optional): T1 value of arterial blood.
- `sliceband` (str, optional): Number of slices per band in a multi-band acquisition.
