# data_import

### load_data
**Description:**
Reads and optionally converts dataset into ASL-BIDS format. It ensures data adherence to the BIDS format and handles conversion using user-defined paramters.
**Format:**
```python
valid, error, img_type, has_structural = load_data(root, params_json, convert=True)
```
Parameters:
* `root` (str): The root directory of the dataset.
* `params_json` (str): Path to the JSON file containing user-defined parameters.
* `convert` (bool, optional): Flag indicating whether to convert data to ASL-BIDS format. Default is `True`

Returns:
* `valid` (bool): 
* `error` (str):
* ``

### check_bids_format

### read_params

### make_sidecar

### convert2bids

### read_asl_bids