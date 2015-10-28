# **Milestone1**
Display slideshow of Photos from user's [Facebook Graph API for User Photos](https://developers.facebook.com/docs/graph-api/reference/user/photos/#publish)
* Execute Facebook Graph API request and return URL to user photos **(done)**
* Draw image to screen using fbi or links2 **(In Progress)**

**Investigate**
* Query Facebook API from js
* Javascript based photo rendering (slideshow, touch, etc)
* [Owl Carousel](http://www.owlcarousel.owlgraphic.com/index.html)
* [Bootstrap](http://getbootstrap.com/javascript/#carousel)

Extensability



# **Setup Dev Environment**
* [How to Set Up a Python Development Environment in Windows](http://www.davidbaumgold.com/tutorials/set-up-python-windows/)
* [Python](https://www.python.org/ftp/python/3.4.2/python-3.4.2.amd64.msi) 3.4.2 for compatibility with Facebook SDK
* [Cygwin](http://cygwin.com/) gives you a Bash terminal and easy installers for OpenSSH and Curl

**KNOWN GOOD SETUP FOR FACEBOOK SDK FOR PYTHON**
* `CD cygdrive/c/python34/lib/site-packages`
* `python virtualenv.py facebookenv`
* `source facebookenv/bin/activate`  (not sure if this command works)
* `python -m pip install -e git+https://github.com/pythonforfacebook/facebook-sdk.git#egg=facebook-sdk`

**Alternative Method (needs to be validated)**
* Get the latest Facebook-SDK version with Python 3.x support by cloning the repo: `git clone https://github.com/pythonforfacebook/facebook-sdk.git`
* Install.rst states that **Python 3.4** is latest version supported.
* Works with Graph API version **2.2**


**Install Requests**
* .. _requests: https://pypi.python.org/pypi/requests

**Using pip package installer for Python**
* .. _pip: http://www.pip-installer.org/

**Using virtualenv for python**
*`sudo python -m pip install virtualenv`
* .. _virtualenv: http://www.virtualenv.org/

**Sample Facebook SDK Code**
* [Sample code for Python Facebook SDK](https://github.com/pythonforfacebook/facebook-sdk/blob/20cc61dd008fa4c1ced0d4726baaeba78d0d1f05/examples/get_posts.py)

**Editing Python Scripts**
* Use Sublime Text editor and update syntax to Python
* You must include hashbang on first line like this: #!/usr/bin/env python
* Save script as .py extension so it can be executed from bash or Cygwin terminal

**Executing python scripts:**
Make sure Python is in your path. For Python 3.4 you would enter the following:
* `echo "PATH=\$PATH:/cygdrive/c/Python34" >> .bash_profile`
* `source .bash_profile`
* `which python` (should return /cygdrive/c/Python34/python)
* From cygwin terminal cd to this dir: `/cygdrive/c/Users/myusername/Documents/github/smartphotoframe`
* execute the script with this command: `python ./get_posts.py`
* From interactive terminal you can execute python like this: `python -c 'print("Hello, World!")'`

**Example1: Get the current version of Python that is installed:**
* cygWin terminal you can do
    `python --version`
* output looks like this: `Python 3.4.2`

**Example2: Execute helloFacebook.py**
* From Cygwin terminal cd to local github directory containing the script helloFacebook.py
* On my machine, the directory is `/cygdrive/c/Users/sean/documents/github/smartphotoframe`
* Note that the root dir is called `cygdrive`
* execute the script and pass your temporary facebook token as argument
* obtain token here https://developers.facebook.com/tools/explorer
* `./helloFacebook.py <token>`

**Facebook Graph API Explorer**
* get a temporary token here: https://developers.facebook.com/tools/explorer/?method=GET&path=me%3Ffields%3Did%2Cname&version=v2.5

<br>
**Additional Documentation for Python**

* Python Tutorial: https://docs.python.org/3.5/tutorial/index.html
* Python Docs: https://docs.python.org/3.5/index.html



**Pip Setup (Does not work with Python 3.x)**
**Install Facebook SDK using PIP**
* Official release install the [Facebook Python SDK](http://facebook-sdk.readthedocs.org/en/latest/install.html):  **python -m pip install facebook-sdk**
* Default installed into this directory: "C:\Python34\Lib\site-packages\facebook.py"

**Install Requests using PIP**
* `python -m pip install requests`

**Install Virtualenv using PIP**
* `python -m pip install virtualenv`

**Install Links2 using apt-get**
* Note: This works on Raspbian, not sure how to do this on Cygwin yet

**Install Linux FrameBuffer Image Viewer**
* [apt-get -y install fbi](https://github.com/notro/fbtft/wiki/Framebuffer-use)
* [FBI Documentation](http://manpages.ubuntu.com/manpages/vivid/man1/fbi.1.html)


**Install Cygwin apt-cyg for package management**
* https://github.com/transcode-open/apt-cyg
* `lynx -source rawgit.com/transcode-open/apt-cyg/master/apt-cyg > apt-cyg`
* `install apt-cyg /bin`



# ****Raspberry Pi Setup****
* Default logon is 
  ` pi`
   `raspberry`
* Default Raspbian will boot to Desktop. Change this by running `sudo raspi-config`
* 3. Boot Options > B2 Console Autologin
* launch desktop GUI from console `startx`

**How to SSH into your Raspberry Pi**
* [Step by Step Here](https://www.raspberrypi.org/documentation/remote-access/ssh/unix.md)
* From pi get the IP address `hostname -I`
* From PC `ssh pi@<IP>`

**Use Git to clone the repo and get the latest code on RasPi**
* git clone https://github.com/smc1138/SmartPhotoFrame.git

**Make sure you have execute Permissions for helloFacebook.py**
* `chmod u+x ./helloFacebook.py`
* note: file perms revert back to `-rw-r--r-- `when you git pull

**Install Facebook-SDK on RasPi**
* `sudo python -m pip install facebook-sdk`

**Install Python 3** [details for Raspberry Pi here](https://www.raspberrypi.org/documentation/usage/python/more.md)
* `sudo apt-get install ipython3`

**Execute helloFacebook.py**
* `python3 ./helloFacebook.py <token>`


**KNOWN GOOD SETUP FOR FACEBOOK SDK FOR PYTHON ON RASPBERRY PI**
* `CD /usr/lib/python3.4/site-packages`
* `python virtualenv.py facebookenv`
* `source facebookenv/bin/activate`  (not sure if this command works)
* `python -m pip install -e git+https://github.com/pythonforfacebook/facebook-sdk.git#egg=facebook-sdk`


**DRAFT**
**Install Python 3.4.2 on RasPi**
* `wget https://www.python.org/ftp/python/3.4.2/Python-3.4.2.tgz`
* `tar -xzf Python-3.4.2.tgz`
* `cd Python-3.4.2`
* `./configure`
* `make`
* `sudo make install`