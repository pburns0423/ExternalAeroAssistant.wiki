# Planning and Scope Notes

## v0.1 (9/17/15)
* Want to make y+ calculator similar to cfd-online. See http://www.cfd-online.com/Tools/yplus.php
* Trevor has an updated design for the calculator app

<img src="https://github.com/pburns0423/ExternalAeroAssistant/blob/master/src/img/Layout0.1.png" alt="Updated draft layout showing y+ calculator" />

## v0.0 (4/15/15)

* Have prism layer calculator read in initial values from a mesh continua/operation the user chooses
* Limit ourselves to the 6 prism layer setting permutations (2 stretching functions & 3 specifications)
* Calculate secondary prism layer quantities (which will depend on the permutation) based on user specified values, e.g. - near-wall thickness, near-core thickness, esimtated NCLAR, ...
* Separate the **_calculation_** of prism layer properties with the _**updating**_ of the mesh continua/operation
* Estimate boundary layer properties based on a user input of U_inf and \nu 
    * Calculate y+ values, the distance can take either the calculated near-wall spacing or a user-input value
    * Calculate total boundary layer thickness (based on flat plate, standard Re-based growth) and determine if prism layer total thickness is adequate
    * Create an XY Plot to show the theoretical u+ vs y+ distribution for a given prism layer specification
* Initial Layout
    * I'm wondering if this is going to get a bit crowded when we include both the prism layer specifications and the boundary layer properties sections. I guess we need to throw out some layouts before I get worried about it not fitting.
    * For the above layout, I would have all computed values be written to the output window and the red **_Stretching Parameter_** text would update for different combinations of stretching function and distribution mode.

<img src="https://github.com/pburns0423/ExternalAeroAssistant/blob/master/src/img/Layout0.png" alt="Draft layout for prism layer tool" />