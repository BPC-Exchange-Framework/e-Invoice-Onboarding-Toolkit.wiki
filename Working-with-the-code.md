# Working With the Code

Here's what you need to do to get started.

* Install Python.  Use a minimum of Python 3.6.

* Create a Python viritual environment.  

* The benefits of creating and running the code in Python virtual software development environment can't be overstated.

* The virtualizaiton method is a matter preference in terms of tools.  Developers on the project have used  conda, venv, virtualenv and pipenv.  

* Create your virtual enviroment:

* Use pip for module and package management

* First, make sure pip is up to date in your non-virtual python installation:

* python -m pip install --upgrade pip

* (If you are using a mac or a system where the python 3 install is not direclty alias'ed or on path, substitute whatever is needed to call python.)

* <u></u>Execute "pip list" to see what's installed in the base python installation.  There shouldn't be more than two or three packages.

* Run the command to create your virtual environment: 

```
python -m venv .einvoice
```

* Source the script file to activate the virtual environemnt

```
source ./.einvoice/bin/activate
```



This will place the virtual environment name at the beginning of the prompt of console you're working in.  

From here you are running in the virual environment.  Any modifications made to the enviornment should be isolated to your virtual.  You can work on code located anywhere on your filesystem after activating the virutal environment.  

* Get the code:
  
  Viewers of this page are presumed to be able to access github.  
  
  It is entirely possible to pull the code from github anonymously using a link from within the repo to do so.
  
  If you want to do more than anonymously pull code and contribute:
1. Create a github account.

2. install the github cli or the github desktop application

3. Configure your personal profile and ssh keys to securely submit code to the repository.
* Pull the code from github.  
  
  * Look for the green "Code" button which will provide links to clone the code using https, ssh, the git desktop, or a zip file.
  
  * This going to pull the repo at the root ./e-invoice-Onboarding-Toolkit.
  
  * Open the folder as a project within your IDE or editor of choice.






