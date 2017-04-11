## Requirements ##

* Python3 (version 3.5 or later)
    - NumPy
    - SciPy
    - Matplotlib
    - Colour

## Setup on Linux ##

## Setup on OS X ##

## Setup on Windows ##

1. Download *python* from [Official website](https://www.python.org/) and install.
2. Open cmd
3. Add *python* and *pip* paths to cmd
4. Download *numpy*, *scipy*, *matplotlib*, *colour-science* plugins (*.whl* files) from [this page](http://www.lfd.uci.edu/~gohlke/pythonlibs/) and move the plugins to current directory.
5. Install the plugins using pip
```
% pip install numpy-*.whl scipy-*.whl matplotlib-*.whl colour_science-*.whl
```

## Setup on MSYS2 (Windows 64bit) ##

1. Open MinGW64 terminal
2. Install *python*, *pip*, *numpy*, *scipy* and *matplotlib* using pacman
```
% pacman -S mingw-w64-x86_64-python3 mingw-w64-x86_64-python3-pip mingw-w64-x86_64-python3-numpy mingw-w64-x86_64-python3-scipy mingw-w64-x86_64-python3-matplotlib
```
3. Install *colour-science* using pip
```
% pip3 install colour-science
```
