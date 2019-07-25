**Welcome to the DeepLearning-TumorHypoxia wiki!**

**DEEP_LEARNING_TUMOR_HYPOXIA PIPELINE**

1. **DATA DOWNLOAD:**

  a. Download manifest file from GDC DATA Portal using a list of patient ID from **Molecular landmarks of tumor hypoxia across cancer type**(ref.1) Supplementary Table1.

  b. Split the manifest files into smaller sets to speed up the download since wsi images are large files as large as 5 GB

  c.The GDC Data Transfer Tool can be downloaded from https://gdc.cancer.gov/access-data/gdc-data-transfer-tool ( use either the user interface or for larger data sets use command line client )

    # FOR COMMAND LINE DOWNLOAD (you can create a conda environment)
    # For me it worked well with python version2.7 but not with python 3.7
    $  ./gdc-client download -m manifest.txt

2. **DATA PRE-PROCESSING:**

      I. **TILE GENERATION**

   a.The 13031 images were split into 362 directories with 50 images each. The splitting was done in ascending order of the number of tiles. The number of tiles per image was calculated using DeepZoom Generator class (sort_num_tiles.py) which is an OpenSlide object wrapper. (refer https://openslide.org/api/python/)

   b.Tiles for each of the directory were written in an initially empty directory tile_out (362 such directories). Tiling was done using deepzoom_tile.py



