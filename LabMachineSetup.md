# Ubuntu 


# Networking

# Git

## Installation
check that git is installed first
```
git --version
```

If installed then proceed to the next section of account set up. If not then continue with installation process...


Install git with the following command (assuming Ubuntu Machine)
```
sudo apt install git
```
If on a different machine refer to the following link for additional download information [git](https://git-scm.com/download/linux)


## Set Global user and email that will be attached to all commits

set the username
```
git config --global user.name "[name]"
```

set the email
```
git config --global user.email "[email address]"
```


## [Git Cheatsheet](https://training.github.com/downloads/github-git-cheat-sheet.pdf)



# Python Virtual Environments
use [venv](https://docs.python.org/3/library/venv.html)

[other venv documentation](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/)

## Create the new virtual environment
```
python -m venv 
```

### Errors
It is possible that you will encounter an error such as the following...

```

The virtual environment was not created successfully because ensurepip is not
available.  On Debian/Ubuntu systems, you need to install the python3-venv
package using the following command.

    apt install python3.8-venv

```
To resolve this error install the proper version of the venv package as stated in the error.
See example below:

```
sudo apt install python3.8-venv
```

Run the environment creation command again after the installation has been completed

## Activate Virtual Environment

```
source <venv>/bin/activate
```

## Deactivate Virtual Environment

```
deactivate
```

## Delete Virtual Environment
same as removing a directory
```
rm -r <venv>
```

## Install Packages

Make sure that environment is activated and that python corresponds to python3

### Use Pip
Upgrade pip

```
python -m pip install --upgrade pip
```

### Package Installation

```
python -m pip install <packagename>
```

An alternative method of installation is to use:

```
pip install <packagename>
```
This will not be used as we want to ensure that packages are being installed to the correct interpreter instead of globally.

### Editable Package Installation

If have cloned a package from github and are wanting to utilize this as a package while also editing it continuously then perform the following...

first cloning the repo

```
git clone <http repo link>
```

the use the following command after moving repo to project repos location or desired location and navigating to top level of the repo.

```
 python -m pip install -e .
```


# Anaconda 

## Installation
see:
https://docs.anaconda.com/free/anaconda/install/linux/
## Using Anaconda with Existing Python Installation Set as PYTHONPATH
```
eval "$(/home/usr/anaconda3/bin/conda shell.YOUR_SHELL_NAME hook)"
```
Where "YOUR_SHELL_NAME" is likely `bash` but use the following to check:
```
echo $SHELL
```

