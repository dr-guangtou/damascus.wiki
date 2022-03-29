## Sample Selection Strategy and Design the Input Catalog


- Updated: 2022-03-29

---- 

- The DR9 data description is [here](https://www.legacysurvey.org/dr9/description/)
	- For `DECaLS`, there are about 10K deg$^2$ with $>3$ passes of all three-band data (`grz`). We should focus on these regions.

- [Siena Galaxy Atlas' note about `legacyhalos` ellipse fitting procedure](https://www.legacysurvey.org/sga/sga2020/#ellipse-fitting)

### Sample Selection 

- We have two options:
	1. Only consider the objects with DESI spec-z (e.g., in the `Fuji` release). Then we can start from the spec-z catalog, matched to the `Tractor` catalog, and maybe also get the initial M/L estimate (or the stellar mass estimate) from John Mostakas' [`fastspecfit`](https://github.com/desihub/fastspecfit) or ChangHoon Hahn's [`PROVABGS`](https://github.com/changhoonhahn/provabgs). 
		- The pros. of this approach are 1). we don't need to worry about photo-z, and 2) SED fitting uncertainty will be lower as well. If there are available SED fitting results, we can make an initial stellar mass cut.
		- The cons. of this approach is that the selection function depends on the DESI one...which makes it harder to get a sample that is useful for cluster finder works.
	2. Or we can start from the the whole DECaLS sample: 
		- Join the `tractor` and the photo-z catalog by Rongpu
		- Make initial quality, magnitude, color, and photo-z cut. 
		- We could also match the remaining sample with the DESI spec-z to make it more reliable. 
		- The pros. are 1) we could start doing this now, and 2) it will provide a sample that covers the entire DECaLS footprint in a consistent way. 
		- The cons. are 1) have to deal with photo-z related uncertainties; 2) sample size will be quite large. Although we could do this `brick` by `brick`, or `sweep` by `sweep`.

#### The DECaLS catalogs

- The `sweep` catalogs are stored [here](https://portal.nersc.gov/cfs/cosmo/data/legacysurvey/dr9/south/sweep/).
	- This includes both the [`tractor`](https://portal.nersc.gov/cfs/cosmo/data/legacysurvey/dr9/south/sweep/9.0/) and the [photo-z](https://portal.nersc.gov/cfs/cosmo/data/legacysurvey/dr9/south/sweep/9.0-photo-z/) catalogs.
		- The `tractor` catalog is named like: `sweep-000m005-010p000.fits`
		- The photo-z catalog is named like: `sweep-000m005-010p000-pz.fits`
	- There are **455** `sweep` in total.

- [ ] Write a Python function to read in the `tractor` and photo-z catalog of the same `sweep`, and joined them; only keep the relevant columns.

- [ ] Design a standardized input catalog format with all the necessary columns
	- Must have: ID, RA, Dec, size of the cutout, and redshift

#### DESI spectra data and related cuts 

- [ ] Figure out the spec-z catalogs available in the `Fuji` and `Guadalupe` data release. 
- [ ] Need to understand the overlap between the current release and the DECaLS/HSC footprint.

#### Image quality cuts

- Need to combine the `BRICKID` and `OBJID` to get a unique object ID. 
	- So can organize the files into a directory structure like: `SWEEP/BRICK/OBJID`
- Only use the primary object; get rid of the ones with saturated center (could be caused by nearby objects).

- Need to make object type (`TYPE`) cuts: get rid of the stars and the forced exponential with fixed size too. 
- `NOBS > 3` sounds reasonable; there are also PSF size and `GALDEPTH`. 
- Quality flags: `FRACMASKED_[G/R/Z]` and `[ANY/ALL]MASK_[G/R/Z]`.

- [ ] Design the quality cuts; visualize some of the rejected targets.

#### `Tractor` magnitude and color cuts

- [ ] Use the COSMOS2020 `Tractor` catalog as a guidance: 
	- Select galaxies that are at: $0.0 < z < 0.6$, make a stellar mass cut at $M_{\star}=10^{10.8} M_{\odot}$, and check the magnitude and color distributions using filters that are similar to the DECam ones. Design the `Tractor` magnitude and color cuts.

#### Photo-z cut

- Photo-z catalog contains a small number of columns:
	- For photo-z, there are the mean and median values; the standard deviation; the lower/upper 1 & 2 sigma bounds; available spec-z and their surveys; flag to indicate whether the object was in the training set.

- [ ] Need to understand the selection of photo-z targets. 
	- Only a fraction of objects from one `sweep` has photo-z; it makes sense to get rid of the stars and junks, but don't know what exactly are the criteria now.
	- Also, some of the photo-z catalog has no useful photo-z at all; needs to know what happened. 

### Update `legacyhalos` Code Base 

- Has already forked the `legacyhalos` repo. 
	- Created an `awesome` branch along with the `bin/awesome` folder to contain the object. 
	- There is also a placeholder (`awesome.py`) in the `py/legacyhalos` folder.

#### Existing Problems

- For our previous project, the handling of input catalog is "hard-coded" into the `project.py` file. 
	- We need to be more flexible here. Should allow the `project-mpi.py` script to take care of the input catalog and other options. 
	- This will need some work. We are likely to make use of the `sweep` catalog, so need to be able to read them in one-by-one. 

- If we decide to rely on photo-z for now, we should be careful with the cutout size. Wrong photo-z can lead to cutouts that are too-small or too-big, should decide a lower and upper bound. 

- The current `legacyhalos` CoGs relies on direct aperture photometry. However, for our purpose, it is better to use the profile integration.  
	- Also the "total" flux is from fitting the CoGs with a sigmoid-like function now. 
		- $m(r)=m_{t \alpha t}+m_{0} \log _{e}\left[1+\alpha_{1}\left(\frac{r}{r_{0}}\right)^{-\alpha 2}\right]$
	- My student is looking into that and see if that's reliable and whether there is a more appropriate functional form.