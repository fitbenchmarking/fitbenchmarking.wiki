_This page describes how to add additional software to benchmark against the available problems. The steps below should be used as orientation as there is no straight forward way to adding a software to fitBenchmarking at the moment._

1. In the `fitbenchmarking/fitbenchmarking/` folder, add an extra `elif` for your software in the following functions:
    - fitbenchmarking_one_problem.py -> fit_one_function_def
    - fitting/plotting/plots.py -> get_start_guess_data
    - fitting/prerequisites.py -> prepare_software_prerequisites


2. In the folder `fitbenchmarking/fitbenchmarking/fitting/` create a python script that deals with the specifics of your algorithm. There are examples for the scipy and mantid fitting algorithms.

3. For additional support please see the [home page](Home).
