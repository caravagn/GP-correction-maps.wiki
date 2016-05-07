### Learning Correction Maps via Heteroscedastic regression with Gaussian Processes

This is the **software implementation** of the material presented in 

* _Matching models across abstraction levels with Gaussian Processes_. G.Caravagna, L.Bortolussi and G.Sanguinetti. Submitted.

     **Abstract:** _Biological systems are often modelled at different levels of abstraction depending on the particular aims/resources of a study. Such different models often provide qualitatively concordant predictions over specific parametrisations, but it is generally unclear whether model predictions are quantitatively in agreement, and whether such agreement holds for different parametrisations. Here we present a generally applicable statistical machine learning methodology to automatically reconcile the predictions of different models across abstraction levels. Our approach is based on defining a correction map, a random function which modifies the output of a model in order to match the statistics of the output of a different model of the same system. We use two biological examples to give a proof-of-principle demonstration of the methodology, and discuss its advantages and potential further applications._

***

The following code is available:
* Example 1 -- **Henri-Michaelis-Menten**: **Matlab** code for the differential equations studied in the paper (used to generate data for regression), and the fixed-variance regression schema, that is based on a wrapper of the Rasmussen and Williams's toolbox [Gaussian Processes for Machine Learning](http://www.gaussianprocess.org/gpml/code/matlab/doc/) -- version 3.6 provided by [Dimitrios Milio](https://www.inf.ed.ac.uk/people/staff/Dimitrios_Milios.html) (University of Edinburgh). The code is tested with Matlab R2015a.

