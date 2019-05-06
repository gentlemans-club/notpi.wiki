# Make sure your device supports Python 3.0 or newer
* [Tutorial for Windows](https://github.com/gentlemans-club/notpi/wiki/Installation-guide#for-windows)
* [Tutorial for Mac](https://github.com/gentlemans-club/notpi/wiki/Installation-guide#for-mac)Tutorial for Mac

## For Windows
### 1. Check your current Python version
Go to Command window and run:

`python -V`

This will return your current version of Python. If you do not have Python 3 already installed, click on [this](https://www.python.org/downloads/windows/) link and install the latest version.

### 2. Clone the repository

`git clone https://github.com/gentlemans-club/notpi.git`

### 3. After cloning, run:

`pip install .`

This command will install pygame for your device, which is necessary for notpi. It is a library for creating applications and games.

## For Mac
### 1. Check if it is already installed
To see your current Python version, go to Terminal and run:

`python -V`

This will return your current version of Python. If you do not have Python 3 already installed, do the following:

####  1.1 Install Homebrew
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
####  1.2 Install Python 3 using Terminal

`brew install python3`

### 2. Clone the repository

`git clone https://github.com/gentlemans-club/notpi.git`

### 3. After cloning, run:

`pip3 install .`

This command will install pygame for your device, which is necessary for notpi. It is a library for creating applications and games.