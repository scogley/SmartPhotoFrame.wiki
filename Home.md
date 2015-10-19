**Milestone1**
* Display slideshow of Photos from user's [Facebook Graph API for User Photos](https://developers.facebook.com/docs/graph-api/reference/user/photos/#publish)




**Setup Dev Environment**
* [How to Set Up a Python Development Environment in Windows](http://www.davidbaumgold.com/tutorials/set-up-python-windows/)
* [Python](https://www.python.org/ftp/python/3.4.2/python-3.4.2.amd64.msi) 3.4.2 for compatibility with Facebook SDK
* [Cygwin](http://cygwin.com/) gives you a Bash terminal and easy installers for OpenSSH and Curl

**Facebook SDK for Python**
* Get the latest Facebook-SDK version with Python 3.x support by cloning the repo: git clone https://github.com/pythonforfacebook/facebook-sdk.git
* Install.rst states that **Python 3.4** is latest version supported.

============
Installation
============

The SDK currently supports Python 2.6, 2.7, 3.3, and 3.4. The `requests`_
package is required.

We recommend using `pip`_ and `virtualenv`_ to install the SDK. Please note
that the SDK's Python package is called **facebook-sdk**: ::

Installing from Git
===================

For the newest features, you should install the SDK directly from Git.

.. code-block::

    virtualenv facebookenv
    source facebookenv/bin/activate
    pip install -e git+https://github.com/pythonforfacebook/facebook-sdk.git#egg=facebook-sdk

Installing a Released Version
=============================

If your application requires maximum stability, you will want to use a version
of the SDK that has been officially released.

.. code-block::

    virtualenv facebookenv
    source facebookenv/bin/activate
    pip install facebook-sdk

.. _requests: https://pypi.python.org/pypi/requests
.. _pip: http://www.pip-installer.org/
.. _virtualenv: http://www.virtualenv.org/

**Install Facebook SDK using PIP**
* Official release install the [Facebook Python SDK](http://facebook-sdk.readthedocs.org/en/latest/install.html):  **python -m pip install facebook-sdk**
* Default installed into this directory: "C:\Python34\Lib\site-packages\facebook.py"
**Install Requests**
*** $ python -m pip install requests**



* [Sample code for Python Facebook SDK](https://github.com/pythonforfacebook/facebook-sdk/blob/20cc61dd008fa4c1ced0d4726baaeba78d0d1f05/examples/get_posts.py)




**Editing Python Scripts**
* Use Sublime Text editor and update syntax to Python
* You must include hashbang on first line like this: #!/usr/bin/env python
* Save script as .py extension so it can be executed from bash or Cygwin terminal

**Executing python scripts:**
Make sure Python is in your path. For Python 3.4 you would enter the following:
* $ echo "PATH=\$PATH:/cygdrive/c/Python34" >> .bash_profile
* source .bash_profile
* which python (should return /cygdrive/c/Python34/python)
* From cygwin terminal cd to this dir: /cygdrive/c/Users/<myusername>/Documents/github/smartphotoframe
* execute the script with this command: python ./get_posts.py
* From interactive terminal you can execute python like this: 
* python -c 'print("Hello, World!")'

**Example1: Get the current version of Python that is installed:**
* Enter the following from IDLE prompt. note that it returns v3.5 which is NOT compatible with Facebook SDK
* >>> import sys
* >>> print (sys.version)
* 3.5.0 (v3.5.0:374f501f4567, Sep 13 2015, 02:16:59) [MSC v.1900 32 bit (Intel)]

**Facebook Graph API Explorer**
* get a temporary token here: https://developers.facebook.com/tools/explorer/?method=GET&path=me%3Ffields%3Did%2Cname&version=v2.5

<br>
**Additional Documentation for Python**

* Python Tutorial: https://docs.python.org/3.5/tutorial/index.html
* Python Docs: https://docs.python.org/3.5/index.html