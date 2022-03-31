
- For selecting massive galaxies in the DECaLS survey, we match the DECaLS `Tractor` and photo-z catalogs to the COSMOS2020 `Farmer` catalog, which is also based on `Tractor` modeling of more than 30-bands of UV-Optical-NIR images. 

## DECaLS Data

- COSMOS 2 deg$^2$ field is split into two `sweeps`. The DR9 `Tractor` catalogs are here:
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

- Photo-z selection
	- **Safer**: Using the 1-Sigma range of the photo-z PDF (`Z_PHOT_L68 > z_Low` and `Z_PHOT_U68 < z_upp`):
		- There are ~20K galaxies left at $0.05 < z < 0.55$
		- There are ~10K galaxies left at $0.05 < z < 0.45$
	- **More Complete**: Using the 1-Sigma range of the photo-z PDF (`Z_PHOT_U68 > z_Low` and `Z_PHOT_L68 < z_upp`):
		- **Note**: About 4-5 times larger sample
		- There are ~80K galaxies left at $0.05 < z < 0.55$
		- There are ~50K galaxies left at $0.05 < z < 0.45$
	- **Fiducial**: Using the best photo-z (`Z_PHOT_MEAN > z_Low`):
		- There are ~38K galaxies left at $0.05 < z < 0.55$
		- There are ~23K galaxies left at $0.05 < z < 0.45$

---- 

## COSMOS2020 Data

- Using the `Farmer` catalog: `COSMOS2020_FARMER_R1_v2.0.fits`
	- Only keep the useful columns; Only keep the objects with `FLAT_HSC == 0`. There are **958926** objects. 
	- This one has been filtered through the HSC bright star mask. 
	- The RA, Dec boundaries are: RA= [149.22484, 150.81303], Dec=[1.541319, 2.87744]
	- **Note**: Not all objects here have valid `Tractor` models for the HSC bands.
	- Saved as `cosmos2020_farmer_hsc_short.fits`

### Massive Galaxies using `LePhare`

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
		
#### Compared the LePhare and EAZY results

- Always use `LePhare - EAZY`

##### Stellar Mass:

- Relation above $10^{10} M_{\odot}$ is reasonable
	- Offset: -0.16 dex; Std: 0.34 dex
- Relation above $10^{11} M_{\odot}$ is reasonable
	- Offset: -0.05 dex; Std: 0.26 dex
- There is a significant amount of outliers at $8 < \log M_{\star} < 10$ where `LePhare`'s estimates are much higher.
	- Compared to the structures on the redshift v.s. $\Delta\log M_{\star}$ plot, these are mostly $2 < z_{\rm LP} < 4$ objects.

- `EAZY`'s estimates are systematically **higher**
	- Getting closer with higher stellar mass

- Among the `LePhare` massive sample, 
    - There are three with $< 0.5$ dex of stellar mass offset.
        - Check their HSC images: two are junks; the other looks pretty massive.
    - There are five with $> 0.5$ dex of stellar mass offset.
        - Check their HSC images: three are junks; the other two are disc galaxies that doesn't look very massive

##### Redshift

- Generally speaking: `LePhare` is way more likely to have much higher redshift estimates than `EAZY`: especially at $1 < z < 3$, which explains the stellar mass results

- Among the `LePhare` massive sample, 
	- Except for a few outliers, the two photo-z are very consistent for the massive galaxies
	- Check the HSC images of the outliers
	    - Five with $z_{\rm LP} - z_{\rm ZP} < -1.0$: Four are junks

### Massive Galaxies using `EAZY`

- Use the `EAZY` photo-z as the reference for photo-z, stellar mass, and sSFR estimates. 
	- There are **757302** objects with valid HSC five-band photometry and `LePhare` info.

- Using the 1-Sigma range of the photo-z PDF (`ez_z160` & `ez_z840`) and the 1-Sigma range of the stellar mass PDF (`ez_mass_p160` & `ez_mass_p840`) as boundaries:
	- Later we will show that, because the `EAZY` stellar mass estimates are systematically higher than `LePhare`, the number will be significantly higher.
		- In fact, it is almost 3 times higher.
	- Higher redshift cut:
		- $0.05 < z < 0.55$ and $M_{\star} > 10^{10.5} M_{\star}$:  3476
		- $0.05 < z < 0.55$ and $M_{\star} > 10^{10.8} M_{\star}$:  1722
		- $0.05 < z < 0.55$ and $M_{\star} > 10^{11.0} M_{\star}$:  882
		- $0.05 < z < 0.55$ and $M_{\star} > 10^{11.5} M_{\star}$:  81
	- Lower redshift cut:
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{10.5} M_{\star}$:  2369
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{10.8} M_{\star}$:  **1154**; Use this as the fiducial low-z massive galaxy cut.
			- Using just the `ez_mass` won't affect the number a lot, would be **1187**
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{11.0} M_{\star}$:  609
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{11.2} M_{\star}$:  241
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{11.5} M_{\star}$:  43
		- $0.05 < z < 0.45$ and $M_{\star} > 10^{11.6} M_{\star}$:  24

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
		
#### Compared the LePhare and EAZY results

- Always use `EAZY - LePhare`

##### Stellar Mass:

- Relation above $10^{10} M_{\odot}$ is reasonable
	- Offset: -0.16 dex; Std: 0.34 dex
- Relation above $10^{11} M_{\odot}$ is reasonable
	- Offset: -0.05 dex; Std: 0.26 dex
- There is a significant amount of outliers at $8 < \log M_{\star} < 10$ where `LePhare`'s estimates are much higher.
	- Compared to the structures on the redshift v.s. $\Delta\log M_{\star}$ plot, these are mostly $2 < z_{\rm LP} < 4$ objects.

- Among the `LePhare` massive sample, 
    - There are three with $< 0.5$ dex of stellar mass offset.
        - Check their HSC images: two are junks; the other looks pretty massive.
    - There are five with $> 0.5$ dex of stellar mass offset.
        - Check their HSC images: three are junks; the other two are disc galaxies that doesn't look very massive

##### Redshift

- Generally speaking: `LePhare` is way more likely to have much higher redshift estimates than `EAZY`: especially at $1 < z < 3$, which explains the stellar mass results

- Among the `LePhare` massive sample, 
	- Except for a few outliers, the two photo-z are very consistent for the massive galaxies
	- Check the HSC images of the outliers
	    - Five with $z_{\rm LP} - z_{\rm ZP} < -1.0$: Four are junks

---- 

## Matched Catalog

- One-to-one best matches sing 1.5 arcsec as matching distance using `Topcat`
	- The `Farmer` catalog includes the HSC bright star masks, and the DECaLS catalog doesn't have that, so there are a lot of unmatched objects. 
	- There could be DECaLS objects outside the bright star masks that are not matched to `Farmer`, are probably junks, so ignore them now.
	- Saved as: `decals_tractor_photoz_cosmos2020_hsc_farmer_matched_1.5arcsec.fits` 
	
- In the COSMOS2020 `HSC` region, there are **140924** matched objects.

### Convert the HSC magnitudes and colors into the DECam one

- Using the [ProSpect Filter Transforms](https://transformcalc.icrar.org/) service 
   - Choose to use $z=0.3$ to optimize the DECaLS massive galaxy sample. 
   - $g_{\rm DECam} = g_{\rm HSC} - 0.0156$
   - $g_{\rm DECam} = g_{\rm HSC} - 0.016 \times (g_{\rm HSC} - r_{\rm HSC}) - 0.016$
   - $r_{\rm DECam} = r_{\rm HSC} - 0.0467$
   - $r_{\rm DECam} = r_{\rm HSC} - 0.1292 \times (g_{\rm HSC} - r_{\rm HSC}) + 0.0468$
   - $z_{\rm DECam} = z_{\rm HSC} - 0.0233$
   - $z_{\rm DECam} = r_{\rm HSC} - 0.057 \times (r_{\rm HSC} - z_{\rm HSC}) + 0.0027$

### Check the magnitudes and colors

- Further select samples that have valid photometry:
	- Useful DECaLS `grz` and HSC `grizy` photometry (including valid uncertainties): **120811** objects 
		- Can safely assume our targets shouldn't be bothered by these criteria as long as the image quality is Ok.
	- If require useful `LePhare` photo-z and stellar mass estimates: **89156** objects
		- When also require useful SFR and sSFR estimates: **89011** objects
	- If require useful `EAZY` photo-z and stellar mass estimates: **115485** objects
		- When also require useful SFR and sSFR estimates: **115485** objects

- Right now, it is hard to say which one is more reliable
