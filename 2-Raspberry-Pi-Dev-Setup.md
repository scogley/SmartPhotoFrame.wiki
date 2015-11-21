
# ****Raspberry Pi Setup****
**KNOWN GOOD SETUP FOR FACEBOOK SDK FOR PYTHON ON RASPBERRY PI**
* `sudo python -m pip install -e git+https://github.com/pythonforfacebook/facebook-sdk.git#egg=facebook-sdk`
* `sudo virtualenv facebookenv`
* `source facebookenv/bin/activate`
* `sudo ./helloFacebook.py <token>`  execute the script

**Setup the Pi for First Use**
* Download the latest version of the operating system Raspbian Debian from [raspberrypi.org](http://www.raspberrypi.org/downloads/)
* Then write the OS onto the SD card using the techniques described here: [Windows Based Installation](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)
* Default logon is 
  ` pi`
   `raspberry`
* Default Raspbian will boot to Desktop. Change this by running `sudo raspi-config`
* 3. Boot Options > B2 Console Autologin
* launch desktop GUI from console `startx`

**Install Python 3** [details for Raspberry Pi here](https://www.raspberrypi.org/documentation/usage/python/more.md)
* `sudo apt-get install ipython3`

**Use Git to clone the repo and get the latest code on RasPi**
* `git clone https://github.com/smc1138/SmartPhotoFrame.git` clone the repo
* `git checkout -b <newlocalbranchname> <origin/remotebranchname>` to checkout a new topic branch and setup to track remote

**How to SSH into your Raspberry Pi**
* [Step by Step Here](https://www.raspberrypi.org/documentation/remote-access/ssh/unix.md)
* From pi get the IP address `hostname -I`
* From PC `ssh pi@<IP>`

**Copy files from PC to RasPi**
* scp `helloFacebook.py pi@<IP>:~/temp` this copies the file into the pi user home\temp dir
* Example:  `scp helloFacebook.py pi@192.168.1.8:~/photoframe`
* more examples here [http://www.hypexr.org/linux_scp_help.php](http://www.hypexr.org/linux_scp_help.php)

* Alternative: Use WinSCP http://sourceforge.net/projects/winscp/

**Edit text files on RasPi**
* `sudo nano hello_world.py`

**Make sure you have execute Permissions for helloFacebook.py**
* `chmod u+x ./helloFacebook.py`
* note: file perms revert back to `-rw-r--r-- `when you git pull

**Execute helloFacebook.py**
* (facebookenv)pi@raspberrypi ~/github/SmartPhotoFrame $ `python ./helloFacebook.py <token>` 

**Install Linux FrameBuffer Image Viewer**
* [apt-get -y install fbi](https://github.com/notro/fbtft/wiki/Framebuffer-use)
* [FBI Documentation](http://manpages.ubuntu.com/manpages/vivid/man1/fbi.1.html)

**Install feh image viewer**
* `sudo apt-get install feh`

*sample usage
* `feh -Y -x -q -D 5 -B black -F -Z -z -r ./` display slideshow with 5 second transition black background
* `feh -Y -x -q -D 5 -B black -F -Z -z -r http://myimgurl.jpg` display image from http

**Install fbi image viewer**

* sample usage
`fbi -noverbose -a -u -t 120 *.jpg`

* To end the slide show press the q key on the keyboard.
* You can refer to the manual on the feh application by typing this into the terminal.

`man feh`

* Here is the explanation of the parameters used in our reference command.

* `-Z Auto Zoom`
* `-x Borderless`
* `-F Fullscreen`
* `-Y hide pointer`
* `-B image background`
* `-q quiet no error reporting`
* `-z Randomise`
* `-r Recursive search all folders in folders`
* `-D Slide delay in seconds`










**DRAFT**
**Install Python 3.4.2 on RasPi**
* `wget https://www.python.org/ftp/python/3.4.2/Python-3.4.2.tgz`
* `tar -xzf Python-3.4.2.tgz`
* `cd Python-3.4.2`
* `./configure`
* `make`
* `sudo make install`