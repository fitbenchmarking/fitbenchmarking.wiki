**Here are some supporting instructions for installing Python 2.7 on different platforms.**
 
[Windows](#Windows)  
[Linux](#Linux)     

## Windows

### Download and Install Python
Download python 2.7 [here](https://www.python.org/downloads/release/python-2715/). From the list at the bottom of the page, please select `Windows x86-64 MSI installer` or `Windows x86 MSI installer`.
Double click and run the installer. When using the default options, Python.exe is installed in `c:\python27`.

### Optionally add the Python 2.7 Directory to your Path Environment Variable
Assuming Python is installed in the default location it is accessible via any command line prompt as `c:\python27\python.exe`. To make it accessible as `python.exe` you’ll need to add the Python 2.7 directory to your “Path” system environment variable.
Go to Control Panel –> System Properties –> Environment Variables and select the PATH variable from the list below:

![Path Variable List](Images/PathVariable.png)

Click **edit** and append the Python path at the end of the string like so:

![Appending Python Path](Images/AppendingPath.png)

Adding `c:\python27\script\` to the path also gives you direct access to executables within that folder also, which may be convenient, such as Pip.

## Linux
Python comes with the supported versions of Ubuntu (18.04 or 16.04).

### Setting up Pip and Setuptools
It also usually has pip installed. If pip is not present in your system, please open a terminal and run
`sudo apt-get install python-pip`
Following this, to get the setuptools package run
`sudo pip install python-setuptools`
