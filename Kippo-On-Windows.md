# Running Kippo on Windows

# Running Kippo on Windows operating systems

Note that this has only been tested on Windows 7 far, but...

## What is needed?

These versions have been proven to work:

- Python 2.6 from http://www.python.org/download/
- Twisted from 8.2.0 or newer from http://twistedmatrix.com/trac/
- PyCrypto 2.0.1 for Python 2.6 from http://www.voidspace.org.uk/python/modules.shtml#pycrypto
- Pywin32-214 from http://sourceforge.net/projects/pywin32/
- Setuptools for installing Zope Interface from an .egg file http://pypi.python.org/pypi/setuptools
- Zope Interface http://www.zope.org/Products/ZopeInterface
- Pyasn1 from http://sourceforge.net/projects/pyasn1/files/

## How to run

`C:\Python26\scripts\twistd.py -y kippo.tac`