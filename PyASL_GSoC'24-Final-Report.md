This Wiki page is the report of my project ["Translate different preprocessing snippets into OSIPI’s perfusion library using python"](https://summerofcode.withgoogle.com/programs/2024/projects/xz92GQuc) as a part of GSoC 2024 at [OSIPI](https://osipi.github.io/).



## Project Overview

OSIPI TF 2.2 is committed to advancing arterial spin labeling (ASL) perfusion imaging by fostering a collaborative environment among ASL researchers, facilitating the sharing of resources and expertise. This project emphasizes the aggregation and translation of existing code snippets to develop a library, PyASL, that is both robust for developers and accessible for users. 

The project involves several tasks:

1. **Investigation:** Understand the existing ASL processing snippets, develop the architecture of the Python library.
2. **Translate and aggregate:** Translate code from languages such as Bash and Matlab to Python, ensuring that the resulting library is modular, reusable, and maintainable.
3. **Documentation:** Create detailed documentation for future contributors and users.



## Project Details

### Data import

To simplify the use of different ASL processing tools for users, the first step is to design a unified and standardized data input format. I developed the `data_import` module to convert input data into the [ASL-BIDS](https://doi.org/10.1038/s41597-022-01615-9) format. The input dataset should have a file structure similar to ASL-BIDS, organized by `rawdata/subject/session/{anat, perf}/`. However, it doesn't need to include JSON sidecars, and the images can be in either Analyze or NIFTI format. Additionally, a JSON file containing some imaging parameters is required. 

Once the dataset is prepared, the `load_data` function can be used to convert the dataset into ASL-BIDS. This function adds the necessary JSON sidecars and converts the images to NIFTI format. It also generates a `data_description.json` file, which contains essential information for further processing.

For more detailed usage instructions, please refer to the [tutorials](https://github.com/Trico01/pyasl/wiki/Tutorials).

<img src="https://github.com/Trico01/pyasl/blob/main/docs/report_image1.png" width="700" />

### Implemented algorithms

#### 1. ASL_MRICloud

Our PyASL includes the [ASL_MRICloud](https://doi.org/10.1002/nbm.4051) algorithm. This function calculates cerebral blood flow (CBF) from single-delay pCASL or PASL data and can also calculate arterial transit time (ATT) from multi-delay data. If T1-MultiAtlas results are provided, the function can coregister CBF (and ATT) maps to T1-anatomical images and apply brain parcellation to calculate the average CBF within specified regions of interest (ROIs). This pipeline follows these steps: `Rescale` -> `Realign` -> `Calculate difference map` -> `Process M0 map` -> `Calculate CBF map`. If `flag_t1` is `True`, `Coregister` -> `Calculate ROI CBF`. The function can be used as follows:

```python
mricloud_pipeline(root, flag_t1, t1_tissue, t1_blood, part_coef)
```

#### 2. ASLtbx

The [ASLtbx](https://www.cfn.upenn.edu/zewang/ASLtbx.php) algorithm can calculate CBF maps from single-delay pCASL, CASL, and PASL data. The pipeline follows these steps: `Reset orientation` -> `Realign` -> `Coregister` -> `Smooth` -> `Create mask` -> `Calculate CBF`. The function can be used as follows:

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

#### 3. DLASL

The [DLASL](https://doi.org/10.1002/jmri.27984) model can denoise the CBF maps in native space. This function performs inference using two pre-trained models provided by the author. The function requires the presence of CBF maps (either 3D or 4D, with filenames matching the specified `pattern` string) and c1-c3 segmentation images (with filenames containing `c1`, `c2`, or `c3`). These files should be located in the `perf` folders under the `derivatives` directory. The function requires TensorFlow version 2.0.0-2.14.0 and can be executed using only CPU resources. The function can be used as follows:

```python
dlasl_pipeline(root, model_selection, pattern)
```

#### 4. Oxford ASL

PyASL includes a wrapper function that calls the [Oxford_ASL](https://asl-docs.readthedocs.io/en/latest/oxford_asl.html) command line tool. This function calculates CBF maps with options for structural image registration and M0 image calibration. It also supports key features such as ‘White Paper Mode’, spatial regularization, and motion correction. The function can be used as follows:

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

For more detailed usage instructions of these algorithms, please refer to the [tutorials](https://github.com/Trico01/pyasl/wiki/Tutorials).

### Documentation

Comprehensive documentation has been developed to support the use of the PyASL library. This includes [tutorials](https://github.com/Trico01/pyasl/wiki/Tutorials) that guide users through the various functions of PyASL, as well as detailed reference manuals for each module, available on the [wiki page](https://github.com/Trico01/pyasl/wiki).



## Future work

* **Adding preclinical data processing tools** - Ongoing.
* **Validation of results** - While the code has been tested, the results have not yet been compared with those produced by the original code snippets.
* **Enhancing the `data_import` module** - While the module currently supports the conversion of datasets with a structure similar to ASL-BIDS, future work will focus on enabling the conversion of datasets in any format.
* **Publishing the library** - Publish PyASL on the OSIPI GitHub repository and make it available on PyPI.
* **Documentation updates** - Update the documentation using more professional tools such as Sphinx or MkDocs.



## Final Words

I think my project was about more than just translating tools to Python; it required understanding the ASL processing pipeline and learning various MRI processing tools. Although I had some background in MRI research, I was initially unfamiliar with perfusion MRI, which led me to spending a lot of time reading papers and understanding the code. This effort gave me a much better grasp of ASL techniques.

The use of ASL in research and clinical applications has been limited by the lack of standardized tools, but ongoing open-source efforts hold the potential to address this challenge. I am looking forward to any positive impact my project would have on facilitating this technique.

Finally, I would like to express my gratitude to the OSIPI community for providing this opportunity. Special thanks to my mentors, Maria Mora and Zhiliang Wei, for their incredible support and patience throughout the project. I’m also grateful to Siddharth for his help with code testing.

