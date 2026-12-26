# AP-Liver-Scan-Area-Pipeline

A CellProfiler pipeline that measures the percentage of tissue area positive for alkaline phosphatase (AP) staining in whole-section scans of mouse liver. It was used to quantify AAV-mediated AP expression in host mouse liver.

> \*\*Citation:\*\* Burke MJ, Yue Y, Han J, et al. Manuscript under review at \*Nature Communications\* (NCOMMS-25-90002B).
> \*\*Archived release (DOI):\*\* https://doi.org/(PENDING)

## Files

|File|Description|
|-|-|
|`AP\_Area\_Pipeline.cppipe`|CellProfiler pipeline (plain text: every module and setting can also be read in any text editor)|
|`LICENSE`|MIT license|
|`CITATION.cff`|Citation information|

To use it, open CellProfiler, choose File > Import > Pipeline from File, select `AP\_Area\_Pipeline.cppipe`, then drag your images into the Images module.

## Requirements and imaging

* CellProfiler 4.2.6 (https://cellprofiler.org/); no plugins are required.
* In the manuscript, slides were scanned at 4X objective magnification on a BioTek Lionheart LX automated microscope (1.647 µm/pixel).

## Usage notes

1. Pipeline is optimized for single-channel RGB TIFF images. Adjust accordingly.
2. Results are exported in pixels and should be converted to appropriate units.
3. Update Regex to match your unique image filenames for metadata extraction.
4. It is recommended to use your own custom absorbance calibrator images for the UnmixColors Module. More information at: https://carpenter-singh-lab.broadinstitute.org/blog/unmixcolors-modules-tutorial
5. This pipeline uses 3 different methods of automatic thresholding (Otsu Adaptive, Otsu Global, and Robust Background). Use the thresholding approach that produces the most accurate results in the auto-saved QC images. In our study, we chose Robust Background for final data collection.
6. This pipeline is purpose-built for large, stitched whole-section scans. It incorporates automatic detection of tissue edges and holes (ie. area within large blood vessels). This may be incompatible with high magnification or cropped images. Optimize accordingly.

## Author

Pipeline developed by Matthew J. Burke ([ORCID](https://orcid.org/0000-0002-9112-5452); Department of Molecular Microbiology and Immunology, School of Medicine, University of Missouri, Columbia, MO).

## License

MIT License (see `LICENSE`).

## Citation

Burke MJ, Yue Y, Han J, et al. Manuscript under review. This citation will be updated on publication.

