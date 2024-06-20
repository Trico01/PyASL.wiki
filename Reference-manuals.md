# data_import

## load_data
### Description
Reads and optionally converts dataset into ASL-BIDS format. It ensures data adherence to the BIDS format and handles conversion using user-defined paramters.
### Format
```python
load_data(root, params_json, convert=True)
```
Parameters:
* `root` (str): The root directory of the dataset.
* `params_json` (str): Path to the JSON file containing user-defined parameters.
* `convert` (bool, optional): Flag indicating whether to convert data to ASL-BIDS format. Default is `True`

## check_bids_format
### Description
Verifies if a given root path follows the pre-required BIDS format. It checks the presence and structure of necessary directories and files within the dataset.
### Format
```python
valid, error, img_type, has_structural = check_bids_format(root)
```
Parameters:
* `root` (str): The root directory of the dataset.

Returns:
* `valid` (bool): Flag indicating whether this function runs without error.
* `error` (str): Error information.
* `img_type` (str): Image file format (`.nii` or `.img`).
* `has_structural` (bool): Flag indicating whether the dataset has structural images.

## read_params
### Description
Reads and validates user-defined parameters from a JSON file. It ensures that all necessary parameters for ASL data processing are present and correctly formatted.
### Format
```python
valid, error, params = read_params(params_json)
```
Parameters:
* `params_json` (str): Path to the JSON file containing user-defined parameters.

Returns:
* `valid` (bool): Flag indicating whether this function runs without error.
* `error` (str): Error information.
* `params` (dict): Parameters read from the JSON file.

## make_sidecar
### Description
Generates JSON sidecar files for ASL and structural MRI data, as well as a TSV file containing aslcontext information. It processes user-defined parameters and organizes them into the appropriate formats for ASL-BIDS compliance.
### Format
```python
asl_json_data, structural_json_data, tsv_data = make_sidecar(params, num_volumes)
```
Parameters:
* `params` (dict): Parameters read from the user-input JSON file.
* `num_volumes` (int): Number of volumes in the ASL image.

Returns:
* `asl_json_data` (dict): Sidecar information for ASL images.
* `structural_json_data` (dict): Sidecar information for structural images.
* `tsv_data` (dict): ASL context.

## convert2bids
### Description
Converts MRI data from its original format into the ASL-BIDS format. It processes ASL and structural images, converting them to NIfTI format if necessary, and generates associated sidecar files.
### Format
```python
valid, error = convert2bids(root, params, img_type, has_structural)
```
Parameters:
* `root` (str): The root directory of the dataset.
* `params` (dict): Parameters read from the user-input JSON file.
* `img_type` (str): Image file format (`.nii` or `.img`).
* `has_structural` (bool): Flag indicating whether the dataset has structural images.

Returns:
* `valid` (bool): Flag indicating whether this function runs without error.
* `error` (str): Error information.

## read_asl_bids
### Description
Reads data from a ASL-BIDS-compliant dataset. It extracts relevant metadata and organizes it into a data description JSON file.
### Format
```python
read_asl_bids(root, img_type, has_structural)
```
Parameters:
* `root` (str): The root directory of the dataset.
* `img_type` (str): Image file format (`.nii` or `.img`).
* `has_structural` (bool): Flag indicating whether the dataset has structural images.