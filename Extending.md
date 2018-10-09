## Adding Additional Problem Groups

DISCLAIMER: To add a set of problem files, you should have a working knowledge of how to code some basic python functions. FitBenchmarking is heavily documented in the code so if you encounter any difficulties, the solution probably lies somewhere in the code. Otherwise, you can find other places to get help from [here](Home).

1. The first step to adding additional problem groups is adding your problem file directory in `fitbenchmarking/benchmark_problems/`.

2. Add a function that reads in your problem files if given the directory path in `fetch_data.py` which is located in `fitbenchmarking/fitbenchmarking/parsing`.

3. Modify the `setup_problem_groups.py` file located in `fitbenchmarking/fitbenchmarking/utils/`. Here you should go to the function that deals with setting up the problems for the fitting algorithm that you intend to use (e.g. mantid, scipy) and add an extra elif (guiding comments are provided in the scipy function 'scipydata').

4. In the `fitbenchmarking/parse` folder, create another python file in which you create a function that parses your problem files.
Available examples are the `parse_nist.py` and `parse_neutron.py` files. These return the problem definition parameters in problem objects. YOU MUST USE THESE PROBLEM OBJECTS TO STORE YOUR PROBLEM DATA AS WELL.
To see what kind of data the problem object stores, consult the `utils/test_problem.py` file. Please provide the appropriate types of data for the appropriate fields (the expected types are shown in the `test_problem.py` file).

5. In the same folder, modify `parse.py` by adding an extra elif to parse your problem files. Guiding comments are provided. The `parse_problem_file` function is expected to return a problem object with the (required) problem definition parameters filled.

6. Each software accepts certain function definitions. In `fitbenchmarking/fitting` you can find the basic supported alogrithm files `scipyfit.py` and `mantid.py`. Inside each of these files there is a method named `function_definitions`. Like before, add an elif for your type of problem files in this method. To see what kind of function definitions a certain fitting algorithm (e.g. scipy) expects, you can study the neutron and nist cases as they are pretty different in terms of how the files define the functions and what is actually required for the algorithm.

7. That is it. The benchmarking should take place now without any intervention. There might be small modifications that need to be made depending on case. If you run into problems, please see the [Home Page](Home).

---

## Adding an Additional Software

Adding an additional fitting software is a bit more complex than adding problem grups. The process is outlined in the steps below. These should be used as orientation only, since one cannot predict how your particular software works and if it has some kind of special requirements.

1. In the `fitbenchmarking/fitbenchmarking/` folder, add an extra `elif` in the following `file->functions`:
    - fitbenchmarking_one_problem.py->fit_one_function_def
    - fitting/plotting/plots.py->get_start_guess_data
    - fitting/prerequisites.py->prepare_software_prerequisites
    - utils/setup_problem_groups->setup
2. In the folder `fitbenchmarking/fitbenchmarking/fitting/` create a python script that deals with the specifics of your algorithm.
    - It should contain at least the functions that are called in the `elif` statements that you modified above.
    - Also, the benchmark function return a `result object` (fitbenchmarking/fitbenchmarking/utils/test_result.py) with all the necessary information (depending on what interests you).
    - Along with the results object, it should return a best fit array/object which contains the data of the best fit.
    - The script should deal with any prerequisites that the fitting software requires.
3. There are two examples of these kind of files in `fitbenchmarking/fitbenchmarking/fitting`, represented by the files mantid.py and scipyfit.py.
    - The two fitting software examples illustrate how to deal with quite different prerequisites.
    - They also show how to apply a fitting algorithm to the base data sets (neutron and NIST).
    - Finally, they are quite well documented and hence they should be easy to understand.
