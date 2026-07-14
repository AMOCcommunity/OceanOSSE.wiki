Below we briefly outline the steps required to deliver the initial **OceanOSSE** package and include optional extensions should further development time become available:

## Tasks

**0. Building a skeleton OceanOSSE workflow:**
 * (a) Initial workflow to read configuration (`.toml`) file and define workflow parameters. Pydantic will be used for validation of user inputs to the namelist file. Potentially defining `.toml` files for workflow configuration and sampling strategy separately.

 * (b) Input functions to open ocean model property datasets from file paths provided in the config (.toml) file.

 * (c) Initial templates for `ObsSampler()`, `InstrumentError()` and `ObsRegridder()` Abstract Base Classes.

 * (d) Output functions to write subsampled ocean model property fields to Zarr stores & netCDF file(s).

**1. Prepare NOC Near-Present Day 3-dimensional temperature and salinity fields for the North Atlantic (monthly-mean fields).**

**2. Constructing Argo profile database to represent historical Argo profile float sampling using EN4.2.2 profiles available from the [**UK Met Office**](https://www.metoffice.gov.uk/hadobs/en4/index.html).**

**3. Creating `ObsSampler()` base class and inheriting `ArgoSampler()` class to perform platform-equivalent subsampling of a 3-dimensional ocean model property field using:**

 * (a) a simple upper 2000m sampling (i.e., replace upper 2000 m of a climatology with time-evolving ocean model outputs assuming perfect sampling by Argo).
 * (b) a probability sampling based of historical Argo sampling likelihoods. This consists of several stages:

    - Open Argo profile database from JASMIN cloud object storage.
    - Bin historical Argo profile observations onto ocean model grid (assume curvilinear - longitude(j, i), latitude(j, i) to begin with) for each month.
    - Compute monthly probability map of historical Argo profile observations on the input ocean model grid.
    - For every month of the ocean model time series, randomly sample N Argo profiles from the appropriate monthly probability map.
    - Construct an 3-dimensional `xarray.Dataset` (`time`, `j`, `i`) storing the boolean mask (True for sample vertical profile, False for neglect vertical profile).
    - Combine the ocean model land-sea mask, depth mask (allow users to customise the depth of Argo sampling - default would be to select the `k` indices from 0-2000 m) and horizontal Argo profile mask to form a 4-dimensional mask to apply to the time-evolving scalar fields (conservative temperature & absolute salinity).
    - Stack `j` and `i` dimensions into a (tuple) profile dimension in effect flattening our 2-dimensional horizontal field into a single dimension before applying our combined mask to keep only sampled synthetic vertical profiles.


**4. Creating `InstrumentError()` base class to represent uncertainty due to instrument errors in sampling of ocean model property fields.**

**5. Creating `ObsRegridder()` base class and inheriting `OARegridder()`, `IDWRegridder()` class to perform regridding of sampled profiles (including error) back onto the original ocean model grid.**
 * We will include simple statistical interpolation Regridding class initially.
   - (a) Inverse Distance Weighted Interpolation on model `k` levels.
   - (b) Basin masking to avoid artefacts from one ocean basin leaking into another (i.e., do not allow values separated by land to contribute to their respective weighted means).
 * We will then include an Objective Analysis Regridding class to replicate the approaches used in ocean analyses, such as EN4.2.2.
 * Future `ObsRegridder()` classes might include ML sparse interpolation or EOF-based approaches.

**6. Testing subsampled ocean model property fields as inputs to the METRIC Python package used to estimate AMOC diagnostics at RAPID, (MOVE, SAMBA).**
 * We will compare estimated AMOC diagnostics with model ‘truth’ property fields (e.g., original conservative temperature & absolute salinity from NOC Near-Present Day).

**7. Unit & Integration Tests core functions and class methods using pytest framework.**
 * Unit tests will be included with the addition of each new feature to the OceanOSSE main branch.
 * Unit tests will be executed using a GitHub Action `ci.yml` file.

**8. Prepare documentation describing stages of the workflow, creation of configuration files and example applications.**

**9. Release OceanOSSE v0.1.0 on GitHub in AMOCcommunity organisation.**

**10. Initial OceanOSSE release via TestPyPI and PyPI**


## Extension Tasks

**1. Add `MooringSampler()`**

**2. Add `SatelliteSampler()`**

**3. Test a wide variety of AMOC diagnostics (e.g., Sanchez-Franks and Worthington proxies).**
