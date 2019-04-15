# Supported fitting problem definition types

## Fitting problem definition types currently supported
At the time of writing, the types (formats) that are currently support are:
* Native (Fitbenchmark)
* NIST

An example of the native and NIST formats can be seen in `benchmark_problems/Neutron_data/` and `benchmark_problems/NIST/`, respectively.

## Adding new fitting problem definition types

Follow the following steps
1. Create `parse_{type}_data.py` which contains a child class of `BaseFittingProblem` in `parsing/base_fitting_problem.py` that processes the type (format) and initialise the class with appropriate attributes (examples can be found in `parse_{nist/fitbenchmark}_data.py`)
2. In `parsing/parse.py` alter the function `determine_problem_type()` such that it determines the new type
3. In `parsing/parse.py` add a new if statement to `parse_problem_file()`  to call the user defined `parse_{type}_data.py` class