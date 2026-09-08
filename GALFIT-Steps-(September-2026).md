# Running GALFIT on the WISESize Sample (**on draco VMS**)

## 0A. Edit `paramfile.txt`
- Every script henceforth references this textfile in some capacity. In this file you will find the following variables:
    * main_dir (base directory where code is found and outputs will go)
    * path_to_scripts (`main_dir+path_to_scripts` is the path for mucho-galfit code)
    * path_to_images (`main_dir+path_to_images` will contain all of the individual OBJIDXXXXX directories)
    * data_root_dir (base directory for where JM SGA2025 images are stored)
    * tile_path (`main_dir+tile_path` is the location of tiles.fits, which is needed for unWISE PSF code)
    * north_cat_name/south_cat_name (names of north and south catalogs, located in `data_root_dir`)
        * **NOTE: IF YOU HAVE A PARENT CATALOG ALREADY SET UP (`main_catalog`) YOU CAN DISREGARD THIS ITEM**
            * in fact, you should disregard this item.
    * main_catalog (full path to the main, merged catalog. if does not exist, `merge_ns_catalogs.py` will generate table and save it here.)
    * phot_catalog (full path to the elliptical photometry catalog, or where we want the placeholder to be written)
    * html_outdir (where website html and .png files will be saved post-GALFIT)
    * **[remaining variables contain names of the table columns for such information as objid and objname]**
- WHAT TO EDIT:
    - `path_to_images` (currently `galfit_20260908`)
    - `main_catalog` and `phot_catalog`
    - `data_root_dir` (currently `/mnt/astro/sga2025/data/`)

## 0B. Move relevant files to **draco**
- From the parent catalog .ipynb, I have the phot and parent tables saved locally:
    - `$/Desktop/wisesize/wisesize_parent_v0.fits`
    - `$/Desktop/wisesize/wisesize_phot_v0.fits`
- To move them to **draco**,
    - `rsync $/Desktop/wisesize/wisesize_*fits draco:/mnt/astrophysics/wisesize/`

## 1. Set up directory landscape with [setup_galfit_ws.py](https://github.com/rfinn/mucho-galfit/blob/wisesize/utils/setup_galfit_ws.py)
- For every galaxy, this script will:
    - create a subdirectory (OBJID00000 - OBJIDxxxxx), placed in `main_dir + path_to_images`
    - unpack fits images for each wavelength (grz, W1-W4)
    - move these and their INVAR and PSF files to the galaxy's subdirectory
        - if PSF images not available, the script will generate PSFs for WISE images
    - convert INVAR to STD
    - convert JM's SGA2025 *maskbits.fits file to r-band and WISE masks
    - generate galsFOV.txt file comprising objects in primary galaxy's field-of-view
- Usage:
    - `conda activate wisesize`
    - run from root directory
    - IN SERIES:
        - navigate to `$/github/mucho-galfit/utils` directory and run `python setup_galfit_ws.py`
    - IN PARALLEL: 
        - navigate to `$/github/mucho-galfit/utils` and run `python getprimarydirs.py`
            - this will create PrimaryDirs.txt, which the next line requires to create and reference OBJIDs
        - navigate to `$/github/mucho-galfit/parallel` and run `parallel --eta python run1directory.py {} :::: /mnt/astrophysics/wisesize/destination_dir/PrimaryDirs.txt`
        - replace `destination_dir` with your output destination directory, as specified in `paramfile.txt`
- Output:
    - subdirectory for each galaxy, named according to the OBJID
    - in each subdirectory,
        - W1-4, griz images as available
        - W1-4, griz INVAR files as available
        - W1-4, griz noise files as available
        - W1-4 unWISE PSFs
        - galsFOV.txt
        - r-band, WISE masks
        - Legacy optical JPG of galaxy