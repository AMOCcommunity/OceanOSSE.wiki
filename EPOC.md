### Outstanding Tasks

* Applying convective adjustment within the OceanOSSE CLI workflow.
* Tapering of profile anomalies - Is this dependent on the regridding algorithm.
* Documentation - User Guide + Adding Custom Modules / Kernels.

* Implementing moorings in the OceanOSSE framework - high-frequency sampling at fixed point in space.
* Satellite swaths using pyinterp orbits + SWOT (Proof of Concept).

* Time-interpolation for RandomArgoSampler - should we randomly sample and linearly interpolate within a month - necessary for OI regridding.
* Support for higher-frequency input fields (i.e., 5-day means to form monthly mean analyses).

### Experiments for EPOC AMOC Assessment - North Atlantic Focus (RAPID 26.5N -> OSNAP)

* Random Argo (historical sampling) with N (historically informed) profiles.
* Random Argo with N/2, N/4 profiles.
* Random Argo sampling with modified probabilities over the SPNA.
* Random Argo + Moorings.
* Satellite + Argo + Moorings.