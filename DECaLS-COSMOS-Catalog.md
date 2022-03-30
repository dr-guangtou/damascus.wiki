# DECaLS - COSMOS Catalog

- #survey/decals 
- Updated: 2022-03-30

--- 

- For selecting massive galaxies in the DECaLS survey, we match the DECaLS `Tractor` and photo-z catalogs to the COSMOS2020 `Farmer` catalog, which is also based on `Tractor` modeling of more than 30-bands of UV-Optical-NIR images. 

### COSMOS2020 Data

- Using the `Farmer` catalog: `COSMOS2020_FARMER_R1_v2.0.fits`
	- Only keep the useful columns; Only keep the objects with `FLAT_HSC == 0`. There are **958926** objects. 
	- This one has been filtered through the HSC bright star mask. 
	- The RA, Dec boundaries are: RA= [149.22484, 150.81303], Dec=[1.541319, 2.87744]
	- **Note**: Not all objects here have valid `Tractor` models for the HSC bands.
	- Saved as `cosmos2020_farmer_hsc_short.fits`

- Use the `LePhare` photo-z as the reference for photo-z, stellar mass, and sSFR estimates. 
	- There are **674834** objects with valid HSC five-band photometry and `LePhare` info.

- Using the 1-Sigma range of the photo-z PDF (`lp_zPDF_l68` & `lp_zPDF_u68`) and the 1-Sigma range of the stellar mass PDF (`lp_mass_med_min68` & `lp_mass_med_max68`) as boundaries:
	- Given that we are using redshift and stellar mass PDFs, it is very likely the number density will be over-estimated. 
	- Meanwhile, for massive galaxies, COSMOS is not an over-density region at low-redshift, so it may under-represent the number of very massive galaxies.
	- Higher redshift cut:
		- $0.05 < z < 0.55$ and $M_{\star} > 10^{10.5} M_{\star}$:  1373
		- $0.05 < z < 0.55$ and $M_{\star} > 10^{10.8} M_{\star}$:  589
		- $0.05 < z < 0.55$ and $M_{\star} > 10^{11.0} M_{\star}$:  271
		- $0.05 < z < 0.55$ and $M_{\star} > 10^{11.5} M_{\star}$:  25
	- Lower redshift cut:
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{10.5} M_{\star}$:  873
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{10.8} M_{\star}$:  **376**; Use this as the fiducial low-z massive galaxy cut.
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{11.0} M_{\star}$:  168
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{11.2} M_{\star}$:  59
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{11.5} M_{\star}$:  16
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{11.6} M_{\star}$:  9

#### Magnitude and Color Ranges using HSC photometry

- HSC magnitude: 
	- $g_{\rm Max} = 23.2$ mag : 2.7% of the whole sample with this magnitude cut; $g$-band is actually the most constraining one (?)
	- $r_{\rm Max} = 21.6$ mag : 6.5% of the whole sample with this magnitude cut
	- $i_{\rm Max} = 20.8$ mag : 9.1% of the whole sample with this magnitude cut
	- $z_{\rm Max} = 20.3$ mag : 11.1% of the whole sample with this magnitude cut

- HSC colors: only consider $g-r$, $r-z$, and $g-z$:
	- There are tiny fraction of outliers of these objects. Need to use sigma-clipping. 
	- Over the $g-r$ v.s. $r-z$ plane, the massive sample forms a triangular "wedge"-like region.
	- Check the color outliers:
		- On the bluer side, most outliers are junks on the HSC images.
		- On the redder side, most of them are real, red galaxies, but looks indeed really red and compact: could be photo-z error; or some super-compact galaxies.
		- So I think it makes sense to be generous on the redder side; but be strict on the bluer side.

### DECaLS Data

- COSMOS 2 deg$^$ field is split into two `sweeps`. The DR9 `Tractor` catalogs are here:
	- [`sweep-140p000-150p005.fits`](https://portal.nersc.gov/cfs/cosmo/data/legacysurvey/dr9/south/sweep/9.0/sweep-140p000-150p005.fits)
	- [`sweep-150p000-160p005.fits`](https://portal.nersc.gov/cfs/cosmo/data/legacysurvey/dr9/south/sweep/9.0/sweep-150p000-160p005.fits)

- The DR9 photo-z catalogs are here:
	- [`sweep-140p000-150p005-pz.fits`](https://portal.nersc.gov/cfs/cosmo/data/legacysurvey/dr9/south/sweep/9.0-photo-z/sweep-140p000-150p005-pz.fits)
	- [`sweep-150p000-160p005-pz.fits`](https://portal.nersc.gov/cfs/cosmo/data/legacysurvey/dr9/south/sweep/9.0-photo-z/sweep-150p000-160p005-pz.fits)

- Combined these catalogs into a single one and make the COSMOS2020 HSC flag cut:
	- **184140** objects left in the sample.
		- Among them **176523** pass the photo-z selection cut (`NOBS_[G/R/Z] > 1` and `FLUX_IVAR_[G/R/Z] >0`) and also have useful photo-z.
			- And if we restrict to `NOBS_[G/R/Z] >= 3`, there are **136152** objects left.
	- Saved as `decals_tractor_photoz_cosmos2020_hsc.fits`

- Photo-z 
	- Using the 1-Sigma range of the photo-z PDF (`Z_PHOT_L68` and `Z_PHOT_U68`):
		- There are ~20000 galaxies left at $0.05 < z < 0.55$
		- There are ~10000 galaxies left at $0.05 < z < 0.45$