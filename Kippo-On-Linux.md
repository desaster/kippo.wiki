# Running Kippo on Linux

# Running Kippo on Linux

## Debian GNU/Linux 5.0

I've tested Kippo on a Debian, and the installation is quite easy. Running `aptitude install python-twisted` should automatically install all needed dependencies, and everything should just work.

I hope to create a Debian package in near future.

## CentOS 6.3

On Centos 6, the all you need to do is install python-twisted, and all the necessary dependencies will be installed.

## CentOS 5.4

Centos only comes with Python 2.4, so you need to download Python 2.6 from

- http://www.geekymedia.com/tech-articles/rhel5-centos5-rpms-for-python-2-5-and-2-6/

(or wherever you prefer).

After this, install Twisted, Zope Interface, Pycrypto and pyasn1 manually. Remember to use `python26` as the binary when calling setup.py.

- http://twistedmatrix.com/trac/
- http://www.zope.org/Products/ZopeInterface
- http://www.amk.ca/python/code/crypto.html
- http://sourceforge.net/projects/pyasn1/

## Gentoo

Kippo seems to run on a fresh Gentoo installation after installing the following packages via emerge:

- python
- twisted
- twisted-conch
- twisted-web
- zope-interface
- pycrypto
- pyasn1