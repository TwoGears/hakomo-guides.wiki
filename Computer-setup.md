### General Setup

- English, US,
- Don't transfer
- Don't Sign in
- fill data, use password, don't leave blank
- languages: System Preferences->Keyboard->Input Sources->(+)-> Bulgarian phonetic

### Terminal Setup
- **launch terminal**
- **Install vcprompt**
    - `$ mkdir bin`  
    - `$ curl -sL https://raw.githubusercontent.com/djl/vcprompt/master/bin/vcprompt > ~/bin/vcprompt`
    - `$ chmod 755 ~/bin/vcprompt`  
- **copy `.bash_profile`**
    - `$ curl -sL https://raw.githubusercontent.com/TwoGears/hakomo-guides/master/examples/.bash_profile > ~/.bash_profile`

- **make a `.profile` file**
    - `& touch .profile`

- **reload the new `.bash_profile` file**
    - `$ source ~/.bash_profile`

- **make your projects folder (www):**
    - `$ mkdir ~/www`

- **setup ssh**
    ```
    $ mkdir .ssh
    $ ssh-keygen -t rsa -C "your_email@example.com"
    $ echo "ssh-add ~/.ssh/id_rsa" >>  ~/.bash_profile && source ~/.bash_profile
    ``` 
    Now you need to copy-paste the code it gave you to `~/.ssh/config` and also replace the `PATH/TO/PRIVATE/KEY` with the real path to your real new or old key  


ALT+TAB to Finder, press CMD+N, drag the www to the sidebar, for easy access
ALT+TAB to Finder, press CMD+, choose www instead of "All My Files", so "www" loads instead of "All my files"
### Programs:

General instructions: download, open DMG, drag icon to applications, dbl click applications, drag application in dock. Eject disk, delete dmg.
- chrome, download english English!!
- skype: 
- viber
- firefox
- toggl
- google drive
- utorrent
- sequelpro

### SourceTree

- download sourcetree
- download license from here
- run sourcetree: SourceTree->Registration->Import the license


### PostGres + Admin

- postgresapp.com - download
- unzip
- double click, "move to Applications"
- pgadmin download, open, drag to applications and dock

### NodeJS

- [nodejs.com](https://nodejs.org/en/): download the latest stable version and install it

### Sublime Text 3

- download [Sublime Text 3](http://www.sublimetext.com/3)
- install [[Package Control]]
- install [[Plugins]] (Emmet, Linters, LESS Compiler/syntax, others)
- tune the editor by editing the [[Settings]]
- get familiar with ST by reading [[Other ST Resources]]

### Node packages:
```
$ sudo npm install -g jshint gulp cordova ionic ios-sim browser-sync bower
```
Config for jshint. Put it in `www`, to be accessible for all projects
```
$ curl https://raw.githubusercontent.com/TwoGears/hakomo-guides/master/sublime-text/jshint.rc > ~/www/jshint.rc
```

### PIP and Python

- download https://bootstrap.pypa.io/get-pip.py to the desktop  
- ```$ sudo python ~/Desktop/get-pip.py```  
- ```$ sudo pip install flake8 virtualenv```  


### Command Line Tools
```$ gcc```  
then click install or get XCODE


### Homebrew
```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
$ brew doctor
```

### Other
- adobe suite
- ms Office
- account in typingclub.com