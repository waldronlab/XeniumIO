
# Introduction

The `XeniumIO` package provides functions to import 10X Genomics Xenium
Analyzer data into R. The package is designed to work with the output of
the Xenium Analyzer, which is a software tool that processes Visium
spatial gene expression data. The package provides functions to import
the output of the Xenium Analyzer into R, and to create a `TENxXenium`
object that can be used with other Bioconductor packages.

# Supported Formats

## TENxIO

The 10X suite of packages support multiple file formats. The following
table lists the supported file formats and the corresponding classes
that are imported into R.

| **Extension**       | **Class**     | **Imported as**                    |
|---------------------|---------------|------------------------------------|
| .h5                 | TENxH5        | SingleCellExperiment w/ TENxMatrix |
| .mtx / .mtx.gz      | TENxMTX       | SummarizedExperiment w/ dgCMatrix  |
| .tar.gz             | TENxFileList  | SingleCellExperiment w/ dgCMatrix  |
| peak_annotation.tsv | TENxPeaks     | GRanges                            |
| fragments.tsv.gz    | TENxFragments | RaggedExperiment                   |
| .tsv / .tsv.gz      | TENxTSV       | tibble                             |

## VisiumIO

| **Extension**  | **Class**          | **Imported as**   |
|----------------|--------------------|-------------------|
| spatial.tar.gz | TENxSpatialList    | DataFrame list \* |
| .parquet       | TENxSpatialParquet | tibble \*         |

## XeniumIO

| **Extension** | **Class** | **Imported as** |
|---------------|-----------|-----------------|
| .zarr.zip     | TENxZarr  | (TBD)           |

# Installation

``` r
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("XeniumIO")
```

# Loading package

``` r
library(XeniumIO)
```

# XeniumIO

The `TENxXenium` class has a `metadata` slot for the `experiment.xenium`
file. The `resources` slot is a `TENxFileList` or `TENxH5` object
containing the cell feature matrix. The `coordNames` slot is a vector
specifying the names of the columns in the spatial data containing the
spatial coordinates. The `sampleId` slot is a scalar specifying the
sample identifier.

``` r
TENxXenium(
    resources = "path/to/matrix/folder/or/file",
    xeniumOut = "path/to/xeniumOut/folder",
    sample_id = "sample01",
    format = c("mtx", "h5"),
    boundaries_format = c("parquet", "csv.gz"),
    spatialCoordsNames = c("x_centroid", "y_centroid"),
    ...
)
```

The `format` argument specifies the format of the `resources` object,
either “mtx” or “h5”. The `boundaries_format` allows the user to choose
whether to read in the data using the `parquet` or `csv.gz` format.

# Example Folder Structure

Note that the `xeniumOut` unzipped folder must contain the following
files:

        *outs
        ├── cell_feature_matrix.h5
        ├── cell_feature_matrix.tar.gz
        |   ├── barcodes.tsv*
        |   ├── features.tsv*
        |   └── matrix.mtx*
        ├── cell_feature_matrix.zarr.zip
        ├── experiment.xenium
        ├── cells.csv.gz
        ├── cells.parquet
        ├── cells.zarr.zip
        [...]

Note that currently the `zarr` format is not supported as the
infrastructure is currently under development.

## Xenium class

The `resources` slot should either be the `TENxFileList` from the `mtx`
format or a `TENxH5` instance from an `h5` file. The boundaries can
either be a `TENxSpatialParquet` instance or a `TENxSpatialCSV`. These
classes are automatically instantiated by the constructor function.

``` r
showClass("TENxXenium")
#> Class "TENxXenium" [package "XeniumIO"]
#> 
#> Slots:
#>                                                                                                                      
#> Name:                             resources                           boundaries                           coordNames
#> Class:               TENxFileList_OR_TENxH5 TENxSpatialParquet_OR_TENxSpatialCSV                            character
#>                                                                                                                      
#> Name:                              sampleId                              colData                             metadata
#> Class:                            character                   TENxSpatialParquet                           XeniumFile
```

## `import` method

The `import` method for a `TENxXenium` instance returns a
`SpatialExperiment` class object. Dispatch is only done on the `con`
argument. See `?BiocIO::import` for details on the generic. The `import`
function call is meant to be a simple call without much input. For more
details in the package, see `?TENxXenium`.

``` r
getMethod("import", c(con = "TENxXenium"))
#> Method Definition:
#> 
#> function (con, format, text, ...) 
#> {
#>     sce <- import(con@resources, ...)
#>     metadata <- import(con@metadata)
#>     coldata <- import(con@colData)
#>     SpatialExperiment::SpatialExperiment(assays = list(counts = assay(sce)), 
#>         rowData = rowData(sce), mainExpName = mainExpName(sce), 
#>         altExps = altExps(sce), sample_id = con@sampleId, colData = as(coldata, 
#>             "DataFrame"), spatialCoordsNames = con@coordNames, 
#>         metadata = list(experiment.xenium = metadata, polygons = import(con@boundaries)))
#> }
#> <bytecode: 0x622eb1e584c8>
#> <environment: namespace:XeniumIO>
#> 
#> Signatures:
#>         con          format text 
#> target  "TENxXenium" "ANY"  "ANY"
#> defined "TENxXenium" "ANY"  "ANY"
```

# Importing an Example Xenium Dataset

The following code snippet demonstrates how to import a Xenium Analyzer
output into R. The `TENxXenium` object is created by specifying the path
to the `xeniumOut` folder. The `TENxXenium` object is then imported into
R using the `import` method for the `TENxXenium` class.

First, we cache the ~12 MB file to avoid downloading it multiple times
(via
*[BiocFileCache](https://bioconductor.org/packages/3.24/BiocFileCache)*).

``` r
zipfile <- paste0(
    "https://mghp.osn.xsede.org/bir190004-bucket01/BiocXenDemo/",
    "Xenium_Prime_MultiCellSeg_Mouse_Ileum_tiny_outs.zip"
)
destfile <- XeniumIO:::.cache_url_file(zipfile)
```

We then create an output folder for the contents of the zipped file. We
use the same name as the zip file but without the extension (with
`tools::file_path_sans_ext`).

``` r
outfold <- file.path(
    tempdir(), tools::file_path_sans_ext(basename(zipfile))
)
if (!dir.exists(outfold))
    dir.create(outfold, recursive = TRUE)
```

We now unzip the file and use the `outfold` as the `exdir` argument to
`unzip`. The `outfold` variable and folder will be used as the
`xeniumOut` argument in the `TENxXenium` constructor. Note that we use
the `ref = "Gene Expression"` argument in the `import` method to pass
down to the internal `splitAltExps` function call. This will set the
`mainExpName` in the `SpatialExperiment` object.

``` r
unzip(
    zipfile = destfile, exdir = outfold, overwrite = FALSE
)
TENxXenium(xeniumOut = outfold) |>
    import(ref = "Gene Expression")
#> class: SpatialExperiment 
#> dim: 5006 36 
#> metadata(2): experiment.xenium polygons
#> assays(1): counts
#> rownames(5006): ENSMUSG00000052595 ENSMUSG00000030111 ... ENSMUSG00000055670 ENSMUSG00000027596
#> rowData names(3): ID Symbol Type
#> colnames(36): aaamobki-1 aaclkaod-1 ... olbjkpjc-1 omjmdimk-1
#> colData names(13): cell_id transcript_counts ... segmentation_method sample_id
#> reducedDimNames(0):
#> mainExpName: Gene Expression
#> altExpNames(5): Deprecated Codeword Genomic Control Negative Control Codeword Negative Control Probe Unassigned
#>   Codeword
#> spatialCoords names(2) : x_centroid y_centroid
#> imgData names(0):
```

Note that you may also use the `swapAltExp` function to set a
`mainExpName` in the `SpatialExperiment` but this is not recommended.
The operation returns a `SingleCellExperiment` which has to be coerced
back into a `SpatialExperiment`. The coercion also loses some metadata
information particularly the `spatialCoords`.

``` r
TENxXenium(xeniumOut = outfold) |>
    import() |>
    swapAltExp(name = "Gene Expression") |>
    as("SpatialExperiment")
#> class: SpatialExperiment 
#> dim: 5006 36 
#> metadata(1): TENxFileList
#> assays(1): counts
#> rownames(5006): ENSMUSG00000052595 ENSMUSG00000030111 ... ENSMUSG00000055670 ENSMUSG00000027596
#> rowData names(3): ID Symbol Type
#> colnames(36): aaamobki-1 aaclkaod-1 ... olbjkpjc-1 omjmdimk-1
#> colData names(13): cell_id transcript_counts ... segmentation_method sample_id
#> reducedDimNames(0):
#> mainExpName: Gene Expression
#> altExpNames(5): Genomic Control Negative Control Codeword Negative Control Probe Unassigned Codeword Deprecated
#>   Codeword
#> spatialCoords names(0) :
#> imgData names(0):
```

The dataset was obtained from the 10X Genomics website under the [X0A
v3.0
section](https://www.10xgenomics.com/support/software/xenium-onboard-analysis/latest/resources/xenium-example-data#test-data-v3-0)
and is a subset of the Xenium Prime 5K Mouse Pan Tissue & Pathways
Panel. The link to the data can be seen as the `url` input above and
shown below for completeness.

<https://cf.10xgenomics.com/samples/xenium/3.0.0/Xenium_Prime_MultiCellSeg_Mouse_Ileum_tiny/Xenium_Prime_MultiCellSeg_Mouse_Ileum_tiny_outs.zip>

# Session Info

<details>

<summary>

Click to expand <code>sessionInfo()</code>
</summary>

<pre><code>R version 4.6.2 Patched (2026-12-02 r91021)
Platform: x86_64-pc-linux-gnu
Running under: Ubuntu 26.04.1 LTS
&#10;Matrix products: default
BLAS:   /usr/lib/x86_64-linux-gnu/blas/libblas.so.3.12.1 
LAPACK: /usr/lib/x86_64-linux-gnu/lapack/liblapack.so.3.12.1;  LAPACK version 3.12.0
&#10;locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C               LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8    LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C             LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       
&#10;time zone: America/New_York
tzcode source: system (glibc)
&#10;attached base packages:
[1] stats4    stats     graphics  grDevices utils     datasets  methods   base     
&#10;other attached packages:
 [1] XeniumIO_1.7.0              TENxIO_1.16.0               SingleCellExperiment_1.36.0 SummarizedExperiment_1.44.0
 [5] Biobase_2.74.1              GenomicRanges_1.66.0        Seqinfo_1.4.0               IRanges_2.48.0             
 [9] S4Vectors_0.52.1            BiocGenerics_0.60.1         generics_0.1.4              MatrixGenerics_1.26.0      
[13] matrixStats_1.6.0          
&#10;loaded via a namespace (and not attached):
 [1] rjson_0.2.23             xfun_0.64                httr2_1.3.0              lattice_0.23-1           tzdb_0.5.0              
 [6] vctrs_0.7.4              tools_4.6.2              parallel_4.6.2           curl_8.3.0               tibble_3.3.1            
[11] RSQLite_3.54.1           blob_1.3.0               pkgconfig_2.0.3          BiocBaseUtils_1.16.0     Matrix_1.7-8            
[16] dbplyr_2.6.1             assertthat_0.2.1         lifecycle_1.0.5          compiler_4.6.2           BiocStyle_2.42.0        
[21] codetools_0.2-20         htmltools_0.5.9          yaml_2.3.12              crayon_1.5.3             pillar_1.11.1           
[26] DelayedArray_0.40.0      cachem_1.1.0             magick_2.9.1             abind_1.4-8              tidyselect_1.2.1        
[31] digest_0.6.39            dplyr_1.2.1              purrr_1.3.0              arrow_26.0.1.1           fastmap_1.2.0           
[36] grid_4.6.2               cli_3.6.6                SparseArray_1.14.0       magrittr_2.0.5           S4Arrays_1.14.3         
[41] withr_3.0.3              readr_2.2.0              filelock_1.0.3           bit64_4.8.6              rmarkdown_2.32          
[46] XVector_0.54.0           bit_4.6.0                otel_0.3.0               hms_1.1.4                SpatialExperiment_1.24.0
[51] memoise_2.0.1            evaluate_1.0.5           knitr_1.52               BiocIO_1.24.0            BiocFileCache_3.4.0     
[56] rlang_1.3.0              Rcpp_1.1.2               glue_1.8.1               DBI_1.4.0                BiocManager_1.30.28     
[61] VisiumIO_1.10.0          jsonlite_2.0.0           vroom_1.7.1              R6_2.6.1                </code></pre>

</details>
