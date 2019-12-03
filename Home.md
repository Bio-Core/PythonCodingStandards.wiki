# Python Coding Standards for the Bioinformatics Core and HPC Team

## Introduction
The Bioinformatics Core and HPC team at the University Health Network utilizes Python for much of its code base.  Although many historical scripts have been written in Python 2, we have standardized on Python 3 (> 3.6) to ensure modern capabilities and consistent packages.  The following standards are supplementary to the official [Style Guide for Python Code (PEP 8)](https://www.python.org/dev/peps/pep-0008/) which should be read prior to this document.


## Required Reading
* [Python Best Practices](http://docs.python-guide.org/en/latest/)
* [Style Guide for Python code](http://www.python.org/dev/peps/pep-0008/)


## Custom Python Packages
When developing tools, create packages to provide reusable code.  The creation of packages will allow for easy installation, distribution (through [PyPi](https://pypi.org)) and default code base structure.  For those new to creating packages, go through the official [Packaging Python Projects](https://packaging.python.org/tutorials/packaging-projects/).


## Tools
- [Visual Code Studio](https://code.visualstudio.com) - Modern IDE for various programming languages from Microsoft, free
- [Sublime Text](https://www.sublimetext.com) - Modern IDE for various programming languages, free with paid features available on multiple operating systems
- [ViM](https://www.vim.org) - a command line interface editor available for multiple operating systems
- [Emacs](https://www.gnu.org/software/emacs) - part of the GNU suite of tools


### Line Length
* Maximum line length is __100 characters__ with exceptions made for:
    * long import statement
    * URLs


### Code Indentation
Code blocks should be intended with __4 spaces__.  Modern Python interpreters will return an error if mixed tabs and spaces are discovered.

