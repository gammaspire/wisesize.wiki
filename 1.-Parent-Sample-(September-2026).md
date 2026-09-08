# Creating the WISESize Parent Sample

## 1. Move tabulated SGA2025 data to local machine
- https://sga.readthedocs.io/en/latest/sga2025.html
    - I saved the .fits file to `Desktop/wisesize/SGA2025/SGA2025-v1.0.fits`
- This FITS file contains three binary table extensions:
    - hdu=1: contains main SGA table (with redshifts!; SGA2025)
    - hdu=2: the photometry catalog (ELLIPSEPHOT)
    - hdu=3: tractor-source fitting parameters for each SGA galaxy and all sources within its ellipse (TRACTOR)
- SGA2025 is row-matched to ELLIPSEPHOT via the 'SGAID' column
- SGA2025 is row-matched to TRACTOR via the 'REF_ID' column
- *470,625 objects!*

## 2. Apply WISESize redshift cuts
- 0.002 < z < 0.025, from NASA ADAP proposal
- using the SGA2025 'Z' column, only 65.8% (309,646) galaxies contain redshifts (of varying quality depending on bitmasks)
    - will proceed for now without applying Z bitmasks
- SGA2025 galaxies within WISESize redshift: 10.15% (47,772/470,625)

## 3. Create WISESize empty table and 'OBJID' column
- I use the following function to generate unique IDs for every galaxy within the WISESize redshift bounds:
```
def create_OBJIDs(unique_cat):
    formatted_strings = np.array([f"OBJID{num:05}" for num in np.arange(0,len(unique_cat))])
    unique_cat['OBJID'] = formatted_strings  #add the new column
    return unique_cat
wisesize = Table({'OBJID': np.zeros(len(sga2025_z), dtype=str)}) #sga2025_z is the SGA2025 catalog with the aforementioned Z cut
wisesize = create_OBJIDs(wisesize)
```
- length = 47,722 galaxies
- Also included these columns from sga2025_z: 'SGAID', 'GROUP_NAME', 'GROUP_MULT', 'GROUP_PRIMARY', 'RA', 'DEC', 'BA', 'PA'

## 4. Create RA, DEC flag columns that indicate whether the galaxies lie within the WISESize area of the sky
- Using SGA2025 'RA', 'DEC' columns
    - $87^\circ$ < RA < $300^\circ$
    - $-10^\circ$ < DEC < $85^\circ$
- flag columns are named 'RAflag' and 'DECflag'
- WISESize galaxies within RA&DEC constraints: 47.24% (22,568/47,622)

## 5. Create 12 $\mu m$ SNR flag columns
- Will be measuring SNR for two aperture sizes from the ELLIPSEPHOT catalog: AP01 (1.0 x SMA_MOMENT) and AP03 (1.5 x SMA_MOMENT)
    - `FLUX_AP01_W3` / `FLUX_AP03_W3` and `FLUX_AP03_W3` / `FLUX_ERR_AP03_W3`
- I use an SNR_W3 > 10. threshold!
- WISESize galaxies within RA&DEC constraints with SNR_W3 > 10. in AP01 (11,569 galaxies) **or** AP03 (10,818 galaxies): 51.54% (11,608/22,658)


