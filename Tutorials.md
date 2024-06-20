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
    "RepetitionTime": 4.38,
    "EchoTime": 0.0204,
    "FlipAngle": 90,
    "ArterialSpinLabelingType": "PCASL",
    "PostLabelingDelay": 2.0,
    "LabelingDuration": 1.8,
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
| Manufacturer | Row 1, Col 2 | Required |
| ManufacturersModelName | Row 2, Col 2 | Required |
| MagneticFieldStrength | Row 3, Col 2 | Required |
| RepetitionTime | Row 4, Col 2 | Required |
| EchoTime | Row 5, Col 2 | Required |
| FlipAngle | Row 6, Col 2 | Required |
| FlipAngle | Row 6, Col 2 | Required |
| FlipAngle | Row 6, Col 2 | Required |
| FlipAngle | Row 6, Col 2 | Required |
| FlipAngle | Row 6, Col 2 | Required |
| FlipAngle | Row 6, Col 2 | Required |