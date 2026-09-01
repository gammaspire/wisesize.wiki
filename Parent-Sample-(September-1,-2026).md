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
- number of SGA2025 galaxies within WISESize redshift: 10.15% (47,772)

## 3. Create RA, DEC flag columns that indicate whether the galaxies lie within the WISESize area of the sky
- Using SGA2025 'RA', 'DEC' columns
    - $87^\circ$ < RA < $300^\circ$
    - $-10^\circ$ < DEC < $85^\circ$


