_This page describes how to add a problem group to the fit benchmarking software. The default problem groups that come with this software are, at the moment of writing this, neutron and NIST._

1. Add your problem file directory in `fitbenchmarking/benchmark_problems/`. Some examples of how this should look like are available in the same dir.

2. Add a function that reads in your problem file names if given the directory path in `fitbenchmarking/fitbenchmarking/parsing/fetch_data.py`.

3. Call the function written in the previous step in `fitbenchmarking/utils/misc.py` method `setup_fitting_problems`. More guidance provided in the code.

4. In the `fitbenchmarking/parse` folder, create another python file with methods that parse your file and store your data in a problem defintion object provided by fitBenchmarking.

Models examples are found in the `parse_nist.py` and `parse_neutron.py` files. Please follow these closely and use the provided problem object to store all the relevant problem data.
**Your final parsing function should only take the file name to be parsed as an input.**

5. Modify `parse.py` method `parse_problem_file` to call the file you created in the previous step.

6. Depending on how you defined your functions, they might be supported by the available fitting algorithms or not. Please check the `func_def.py` file inside the folder of the supported fitting software you are interested in, found in `fitbenchmarking/fitting`.

7. If you run into problems, please see the [Home Page](Home).
