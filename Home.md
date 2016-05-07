## Learning Correction Maps via Heteroscedastic regression with Gaussian Processes

This is the **software implementation** of the material presented in 

* _Matching models across abstraction levels with Gaussian Processes_. G.Caravagna, L.Bortolussi and G.Sanguinetti. Submitted.

     **Abstract:** _Biological systems are often modelled at different levels of abstraction depending on the particular aims/resources of a study. Such different models often provide qualitatively concordant predictions over specific parametrisations, but it is generally unclear whether model predictions are quantitatively in agreement, and whether such agreement holds for different parametrisations. Here we present a generally applicable statistical machine learning methodology to automatically reconcile the predictions of different models across abstraction levels. Our approach is based on defining a correction map, a random function which modifies the output of a model in order to match the statistics of the output of a different model of the same system. We use two biological examples to give a proof-of-principle demonstration of the methodology, and discuss its advantages and potential further applications._

***

### Example 1 -- **Henri-Michaelis-Menten** enzyme kinetic.

We make availablbe the **Matlab** code for the differential equations studied in the paper (used to generate data for regression), as well as the implementation of the _fixed-variance regression schema_, that is based on a wrapper of the Rasmussen and Williams's toolbox [Gaussian Processes for Machine Learning](http://www.gaussianprocess.org/gpml/code/matlab/doc/). 
* GPML version 3.6;
* GPML wrapper provided by [Dimitrios Milios](https://www.inf.ed.ac.uk/people/staff/Dimitrios_Milios.html) (University of Edinburgh). 

The code is tested with Matlab R2015a. This example is very simple, _no data is saved to disk_, and two figures are provided that are post-processed for inclusion in the manuscript.

Source: execute file `Fixed-Variance/correction_map/map.m` within Matlab

### Example 2 -- **Protein Translation Network** enzyme kinetic.
