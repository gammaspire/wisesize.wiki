## CIGALE Setup

### 0. Install Anaconda [here](https://www.anaconda.com/docs/getting-started/anaconda/install). Then, open a conda terminal!

### 1. Create conda environment in which to install CIGALE dependencies

```
conda create -n cigale python=3.10
```

* Activate the environment

```
conda activate cigale
```

### 2. Install dependencies

```
conda install astropy numpy scipy matplotlib configobj rich
```
### 3. Create source directory

* In the same terminal window, 

```
mkdir $Src/cigale
```
* This will create a cigale subdirectory in the Src directory, wherever that may be located (likely in your home dir)

### 4. Install CIGALE
* Install desired version of CIGALE from [this link](https://cigale.lam.fr/)
* Move the resulting .tar.gz to the source directory from step (3)
* Unzip the tar file!

### 4.5. Insert any needed filters
* $Src/cigale/database_builder/filters
* in filters, add [filter].dat, where [filter] is the name of the filter you would like to add. In this file, the formatting should be:
  * \# filter name
  * \# energy or photon count (e.g., if energy count, type "energy")
  * \# description (if any)
  * wavelength (Angstroms) response (mJy)
    * conversion of nanomaggies to mJy: 1 microJansky = 3.631 x 10$^{-3}$ nanomaggie
* See screenshot below for an example:

<img width="732" alt="Screenshot 2025-04-18 at 1 15 14 PM" src="https://github.com/user-attachments/assets/052c4a3e-5225-4fe9-b8cc-3207ead734c0" />

* To add in a streamlined way that does not involve hopping between directories,

`pcigale-filters add myfilter.dat`

### 5. Initialize setup
* `cd` to the source directory
* type `python setup.py build`
* Divert your attention elsewhere as your terminal window is overrun with print statements for a couple of minutes 
* Once finished, type `python -m pip install -e .` in the SAME directory

## Useful Commands
* To run, first be sure you are in the correct conda environment
  * `conda activate cigale`
* To check the available filters,
  * `pcigale-filters list`

*In the working directory of choice, generate the only file needed to be edited/updated before running CIGALE:
  * `pcigale init`
  * The output will be an empty file called **pcigale.ini**
  * See the [official documentation](https://cigale.lam.fr/documentation/) for further details about what each line of pcigale.ini means
    * a. For the input flux file, the header should look like:
      * \#id redshift WISE1 WISE1_err WISE2 WISE2_err ...
      * OBJID redshift mJy mJy_unc mJy mJy_unc ...
    * b. parameters_file (can leave blank)
    * c. sed_modules --> lists names of SED modules to be used in the run
    * d. analysis_method --> use pdf_analysis
    * e. cores --> number of processing cores used
* `pcigale genconf`
  * will generate the full configuration files in pcigale.ini and pcigale.ini.spec
  * can check/edit the various parameters in this file before the next step
  * if you would like SED.pdf files, set save_best_sed = True
* `pcigale run`
  * will generate an `out` directory containing results.fits, among other files
* `pcigale-plots sed`
  * If run in the same directory that contains `out` and pcigale.ini, and save_best_sed = True, this will output the SED.pdf files in the `out` directory  

## Probability Distribution Functions
* November 11, 2024 --> received cigale_pdf.diff patch from authors of CIGALE, which will allow me to output a reasonable number of probabilities (100) for every indicated SED property in the pcigale.ini file. I have saved this file to my Desktop. 
* To apply the patch, navigate to the root directory (in this case, $Src/cigale), then run

```
patch -p1 < $cigale_pdf.diff
```

*If I want to reverse it at any point,

```
patch -p1 -R < $cigale_pdf.diff
```

* To save the probability distribution function .fits files, set save_chi2 = 'properties' in the pcigale.ini file.
* **IMPORTANT: MUST SET CORES=1 WHEN RUNNING THE PATCH (i.e., when save_chi2 != None). Otherwise, the PDF.fits files will overwrite!**

*I have code set up where I can generate and plot probability distribution functions for output properties. 

## WISESize Pipeline
### 1. Configure params.txt
* This is located in $github/wisesize/wiseseds/params.txt
  * edit path to the repository containing the needed galaxy catalogs (table with redshift and galaxy IDs, photometry fluxes, extinction parameters)
  * edit destination, which is where all of the output cigale files will be saved
  * edit PARAMETERS, including the north and south flux bands to fit, the columnname for the galaxy IDs, the prefix for the flux ID columns, the number of blocks and cores to use, which modules to use for star formation history and the dust model, and whether user would like SED and PDF plots 

### 2. Run CIGALE on all galaxies

```
conda activate cigale
```

`python $/run_cigale_NS.py -params $/params.txt`

* This may take a significant amount of time, depending upon the number of fluxes and module parameters options in `cigale_setup.py.` The default set yields on the order of a few million models against which the flux data are fitted. If fewer or more parameter ranges are desired, you can directly edit the `cigale_setup.py` source code accordingly.

* Running this function will:
    * Create, if it does not already exist, the directory where CIGALE output will be housed
        * the directory path is "destination" in the params.txt file
    * Write the pcigale.ini and pcigale.ini.spec files according to what is indicated in params.txt
    * If marked True (1) in params.txt, convert the flux values in the indicated photometry catalog from nanomaggies to mJy
        * The data in the catalog are NOT overwritten
    * Edit pcigale.ini to contain a slew of parameter values for the params.txt modules
    * Write galaxy_data.txt file with OBJID, redshift, flux, flux_err "columns"
    * Run CIGALE according to your configurations and send output to "destination" path in params.txt!