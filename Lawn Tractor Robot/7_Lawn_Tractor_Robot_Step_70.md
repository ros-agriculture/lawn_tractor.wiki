Step 7.0 Teensy Hello World

I am starting with a Windows machine so I am installing VSCode because PlatformIO is built on top of it. https://code.visualstudio.com/docs/?dv=win
View -> Extensions
Search for platformio-ide

Install
https://docs.platformio.org/en/latest/ide/vscode.html#quick-start
I started a New Project


Then I used a sample project - blink
I put the code in main.cpp

I checked platform.ini and no upload port was present

I added: upload_port = COM6


Compiled
And it failed

I checked ports - none were present
I added upload_port to the ini file

It seems the Teensy loader was installed and used during the upload process



Read through this post: http://blog.cudmore.io/post/2016/02/13/Programming-an-arduino-with-platformio/

On your laptop
The command below uses PIP.  I need to first install PIP1
https://www.rosehosting.com/blog/how-to-install-pip-on-ubuntu-16-04/

$sudo pip install -U platformio
I received warning messages related to PIP and permissions; I continued.

$ mkdir Sites/p5js_plot  (I had to do this in two steps for unknown reasons)
$ cd Sites/p5js_plot
$ platformio init

Open editor (e.g. sublime) and create a hello.world (e.g. blink) program

Open platformio.ini file and update to the Teensy board you are using


Trying this:

These failed.  Maybe an internet issue
sudo apt-get install ros-kinetic-rosserial-arduino
sudo apt-get install ros-kinetic-rosserial




Manual Install of PlatformIO

https://docs.platformio.org/en/latest/core/installation.html

C:\Users\al532>cd C:\Users\al532\Downloads\platformio

C:\Users\al532\Downloads\platformio>python get-platformio.py
Installer version: 0.3.2
Platform: Windows-10
Python version: 3.8.3 (tags/v3.8.3:6f8c832, May 13 2020, 22:20:19) [MSC v.1925 32 bit (Intel)]
Python path: C:\Users\al532\AppData\Local\Programs\Python\Python38-32\python.exe
Creating a virtual environment at C:\Users\al532\.platformio\penv
Updating Python package manager (PIP) in a virtual environment
PIP has been successfully updated!
Virtual environment has been successfully created!
Installing PlatformIO Core
Collecting platformio
  Using cached platformio-4.3.4.tar.gz (190 kB)
Collecting bottle<0.13
  Using cached bottle-0.12.18-py3-none-any.whl (89 kB)
Collecting click!=7.1,!=7.1.1,<8,>=5
  Using cached click-7.1.2-py2.py3-none-any.whl (82 kB)
Collecting colorama
  Using cached colorama-0.4.3-py2.py3-none-any.whl (15 kB)
Collecting pyserial!=3.3,<4,>=3
  Using cached pyserial-3.4-py2.py3-none-any.whl (193 kB)
Collecting requests<3,>=2.4.0
  Using cached requests-2.24.0-py2.py3-none-any.whl (61 kB)
Collecting semantic_version<3,>=2.8.1
  Using cached semantic_version-2.8.5-py2.py3-none-any.whl (15 kB)
Collecting tabulate<1,>=0.8.3
  Using cached tabulate-0.8.7-py3-none-any.whl (24 kB)
Collecting pyelftools<1,>=0.25
  Using cached pyelftools-0.26-py2.py3-none-any.whl (136 kB)
Collecting marshmallow>=2
  Using cached marshmallow-3.6.1-py2.py3-none-any.whl (45 kB)
Collecting urllib3!=1.25.0,!=1.25.1,<1.26,>=1.21.1
  Using cached urllib3-1.25.9-py2.py3-none-any.whl (126 kB)
Collecting idna<3,>=2.5
  Using cached idna-2.9-py2.py3-none-any.whl (58 kB)
Collecting chardet<4,>=3.0.2
  Using cached chardet-3.0.4-py2.py3-none-any.whl (133 kB)
Collecting certifi>=2017.4.17
  Using cached certifi-2020.6.20-py2.py3-none-any.whl (156 kB)
Building wheels for collected packages: platformio
  Building wheel for platformio (setup.py) ... done
  Created wheel for platformio: filename=platformio-4.3.4-py3-none-any.whl size=294325 sha256=3bcc83a5d766bc745dbd2925e2ca3dd64443243de4fa92024f50aa63b4499fce
  Stored in directory: c:\users\al532\appdata\local\pip\cache\wheels\22\76\4e\8451b93142686519520b707538b8ced937c1b7a3e79f369ef5
Successfully built platformio
Installing collected packages: bottle, click, colorama, pyserial, urllib3, idna, chardet, certifi, requests, semantic-version, tabulate, pyelftools, marshmallow, platformio
Successfully installed bottle-0.12.18 certifi-2020.6.20 chardet-3.0.4 click-7.1.2 colorama-0.4.3 idna-2.9 marshmallow-3.6.1 platformio-4.3.4 pyelftools-0.26 pyserial-3.4 requests-2.24.0 semantic-version-2.8.5 tabulate-0.8.7 urllib3-1.25.9

PlatformIO Core has been successfully installed into an isolated environment `C:\Users\al532\.platformio\penv`!

The full path to `platformio.exe` is `C:\Users\al532\.platformio\penv\Scripts\platformio.exe`

If you need an access to `platformio.exe` from other applications, please install Shell Commands
(add PlatformIO Core binary directory `C:\Users\al532\.platformio\penv\Scripts` to the system environment PATH variable):

See https://docs.platformio.org/page/installation.html#install-shell-commands


C:\Users\al532\Downloads\platformio>
