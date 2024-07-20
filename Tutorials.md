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
    "BackgroundSuppression": false,
    "LabelControl": true,
    "SingleDelay": true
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
| ArterialSpinLabelingType | `pCASL` or `PASL` | Required |
| PostLabelingDelay | A value (ms) for single-delay data when `M0Type` is not `Included`; Otherwise should be a vector containing corresponding PLDs for control/label pairs and 0 for M0 scan | Optional, required when `ArterialSpinLabelingType`=`pCASL` |
| LabelingDuration | Labeling duration (ms) | Optional, required when `ArterialSpinLabelingType`=`pCASL` |
| TI | Inversion time (ms). A value for single-delay data when `M0Type` is not `Included`; Otherwise should be a vector containing corresponding TIs for control/label pairs and 0 for M0 scan | Optional, required when `ArterialSpinLabelingType`=`PASL` |
| TI1 | Inverstion time 1 (ms) | Optional, required when `ArterialSpinLabelingType`=`PASL` |
| Looklocker | Flip angle of looklocker acquisition (degree) | Optional, required when using mutli-delay PASL |
| M0Type | `Separate` means there is a separate M0 file in the `perf` folder; `Included` means that the M0 scan is included in the ASL image file; `Estimate` means there is no M0 scan | Required |
| MRAcquisitionType | `2D` or `3D` | Required |
| SliceDuration | For multi-slice 2D acquisition, the time interval between excitations of adjacent slices (ms) | Optional, required when `MRAcquisitionType`=`2D`|
| BackgroundSuppression | `True` or `False` | Required |
| BackgroundSuppressionNumberPulses | Background suppression number of pulses | Optional, required when `BackgroundSuppression`=`True` |
| BackgroundSuppressionPulseTime | Vector containing timing (ms) of the background suppression pulses | Optional, required when `BackgroundSuppression`=`True` |
| BackgroundSuppressionEfficiency | Inversion efficiency | Optional, required when `BackgroundSuppression`=`True` |
| LabelControl | `True` for label-control pair in ASL image, `False` for control-label pair in ASL image | Required |
| SingleDelay | `True` for single-delay data, `False` for multi-delay data | Required |



# asl_mricloud

After loading the dataset, run this code to process the ASL images using ASL_MRICloud:

```python
asl_mricloud_pipeline(root, flag_t1, t1_tissue, t1_blood, labl_eff, part_coef)
```

This function can calculate CBF (and ATT) maps from single- or multi-delay, pCASL or PASL data. If T1-MultiAtlas result is provided, it can coregister CBF (and ATT) maps to T1-anatomical image, and apply brain parcellation to calculate ROI CBF. All processed images are stored in `derivatives` folder under `root`. 

To conduct T1 multi-atlas analysis, please go to [MRICloud](https://braingps.mricloud.org/) website and run Segmentation-T1MultiAtlas for all structural images. Then unzip the result folder, move corresponding folders (`output` for T1-MultiAtlas or `targetx` for T1-MultiAtlas Batch) to `derivatives/subject/session/anat`, which is generated in `data_import`.  



# asltbx

After loading the dataset, run this code to process the ASL images using ASL_tbx:

```python
asltbx_pipeline(root, smooth_fwhm)
```

This function can calculate CBF maps from single-delay pCASL, CASL, and PASL data.
