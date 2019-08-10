# FitBenchmarking
FitBenchmarking is an open source tool for comparing different minimizers/fitting frameworks based on their accuracy and runtimes.

FitBenchmarking is cross platform and should install and run on Windows, Linux and Mac OS. As of this writing the tool does not have instructions and/or code for setting it up to run on specialised hardware.

For questions, requests etc. don't hesitate to contact us on <fitbenchmarking.supp@gmail.com>.

# Content on this wiki
Almost all content on this wiki is for developers with the exception of the Getting Started page.

# What the tool does
The tool creates a table/tables that shows a comparison between the different minimizers available in a fitting software (e.g. scipy or mantid), based on their accuracy and/or runtimes.
An example of a table is:

![Example Table](Images/example_table.png)

This is the result of fitbenchmarking mantid on a set of neutron data. The results are normalised with respect to the best minimizer per problem. The problem names link to html pages that display plots of the data and the fit that was performed, together with initial and final values of the parameters. Here is an example of the final plot fit.

![Example Plot](Images/example_plot.png)

## Currently Benchmarking
---
<div style="text-align: center">
<a href="http://www.mantidproject.org/Main_Page">
<img width="100" height="100" src="https://avatars0.githubusercontent.com/u/671496?s=400&v=4"></a>
<a href="https://www.scipy.org/">
<img width="100" height="100" src="http://gracca.github.io/images/python-scipy.png">
</a>
</div>
