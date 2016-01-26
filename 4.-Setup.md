# Requirements
Python 2.7, NumPy, matplotlib, SciPy, PyQt4

*Note:* Debian based operating systems need probably `pkg-config`.

# Installation
Clone EpiPy: `$ git clone git@github.com:ckaus/EpiPy.git`.

## Unix
Make sure you have installed all [requirements](#requirements).

1. Navigate to `EpiPy/`.
2. Install EpiPy as *root*:
	* (Developer) `$ pip install -e .`
	* (User) `$ pip install .`
3. EpiPy is now available in terminal `$ epipy` .

## Windows
We recommend [WinPython 2.7][1], which includes all [requirements](#requirements).

1. Open your `WinPython Command Prompt` and navigate to `EpiPy/`.
2. Install EpiPy:
	* (Developer) `$ pip install -e .`
	* (User) `$ pip install .`
3. EpiPy is now available in terminal `$ epipy` .

# Uninstall

## Unix
Remove EpiPy as *root*:

* (Developer)
    * Remove project path in file: `/usr/local/lib/python2.7/dist-packages/easy-install.pth`
    * `$ rm /usr/local/lib/python2.7/dist-packages/EpiPy.egg-link`
    * `$ rm /usr/local/bin/epipy`

* (User)
    * `$ pip uninstall epipy`

### Windows
(Developer/User): Open your `WinPython Command Prompt` and execute `$ pip uninstall epipy`.

[1]: http://sourceforge.net/projects/winpython/files/WinPython_2.7/2.7.10.3/ "WinPython 2.7"