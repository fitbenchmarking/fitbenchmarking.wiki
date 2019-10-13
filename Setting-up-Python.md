**Here are some supporting instructions for installing Python 2.7 on different platforms.**
 
[Windows](#Windows)  
[Linux](#Linux)     

## Windows

### Download and Install Python
Download python 2.7 [here](https://www.python.org/downloads/release/python-2715/). From the list at the bottom of the page, please select `Windows x86-64 MSI installer` or `Windows x86 MSI installer`.
Double click and run the installer with the default options.

### Add the Python 2.7 Directory to your Path Environment Variable
In order to make it so you can access Python via any command line prompt (and not just the Python-specific one), you’ll need to add the newly-installed Python 2.7 directory to your “Path” system environment variable. This makes it easier to access Python and run scripts in whatever shell you’re using to using (Command Prompt, PowerShell or Git Bash.)
Go to Control Panel –> System Properties –> Environment Variables and select the PATH variable from the list below:

![Path Variable List](Images/PathVariable.png)

Click **edit** and append the Python path at the end of the string like so:

![Appending Python Path](Images/AppendingPath.png)

Also make sure you include the **C:\Python27\Scripts** in the Path too even if it doesn’t exist yet – this is where your package management tools, unit testing tools, and other command line-accessible Python programs will live.

### Installing pip
There’s a couple of different options for package management in Python, here we are going to use pip.
Pip makes it trivial for us to install Python packages, like `setuptools`. You are going to have to install packages pretty often if we’re working with third party tools and libraries, so this is a must-have.

[Pip has a detailed set of instructions on how to install it from source](https://pip.pypa.io/en/latest/installing/) – if you don’t have the curl command on your system, just use your Git or even your web browser to download the source file mentioned in their instructions.

### Installing setuptools
Installing setuptools, which will be needed for installing the fitbenchmarking package, is straight forward. If pip installed succesfully, just run:
`pip install setuptools`

This concludes the python installation guide for Windows 7/10.


## Linux
Python comes with the supported versions of Ubuntu (18.04 or 16.04).

### Setting up Pip and Setuptools
It also usually has pip installed. If pip is not present in your system, please open a terminal and run
`sudo apt-get install python-pip`
Following this, to get the setuptools package run
`sudo pip install python-setuptools`

This concludes the python installation guide for Ubuntu 16.04/18.04.
