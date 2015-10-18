**Milestone1**
* Display slideshow of Photos from user's [Facebook Graph API for User Photos](https://developers.facebook.com/docs/graph-api/reference/user/photos/#publish)


Web Image Sources: Starting with Facebook first

**Setup Dev Environment**
* [How to Set Up a Python Development Environment in Windows](http://www.davidbaumgold.com/tutorials/set-up-python-windows/)
* To effectively use Python on Windows, you need a few pieces of software:
* [Python](https://www.python.org/downloads/) 3.x
* [Cygwin](http://cygwin.com/) gives you easy installers for OpenSSH and Curl
* Get the latest Facebook-SDK version with Python 3.x support by cloning the repo: git clone https://github.com/pythonforfacebook/facebook-sdk.git
* Official release install the [Facebook Python SDK](http://facebook-sdk.readthedocs.org/en/latest/install.html):  python -m pip install facebook-sdk
* Default installed into this directory: C:\Users\<myusername>\AppData\Local\Programs\Python\Python35-32\Lib\site-packages\facebook_sdk-0.4.0-py3.5.egg-info
* [Sample code for Python Facebook SDK](https://github.com/pythonforfacebook/facebook-sdk/blob/20cc61dd008fa4c1ced0d4726baaeba78d0d1f05/examples/get_posts.py)

**Editing Python Scripts**
* Use Sublime Text editor and update syntax to Python
* You must include hashbang on first line like this: #!/usr/bin/env python
* Save script as .py extension so it can be executed from bash or Cygwin terminal

**Executing python scripts:**
* From cygwin terminal cd to this dir: /cygdrive/c/Users/<myusername>/Documents/github/smartphotoframe
* execute the script with this command: python ./get_posts.py
* From interactive terminal you can execute python like this: 
* python -c 'print("Hello, World!")'


<br>
**Additional Documentation for Python**

* Python Tutorial: https://docs.python.org/3.5/tutorial/index.html
* Python Docs: https://docs.python.org/3.5/index.html
