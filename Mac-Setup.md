# Install the following programs:
* [Visual Studio](https://visualstudio.microsoft.com/downloads/)
* [Visual Studio Code](https://visualstudio.microsoft.com/downloads/)
* [SublimeText](https://www.sublimetext.com/3) [optional]
* [Mysql](https://dev.mysql.com/downloads/mysql/)
* [SourceTree](https://www.sourcetreeapp.com/)
* [Toggl](https://toggl.com/toggl-desktop/)
* [Google Drive Filestream](https://support.google.com/a/answer/7491144?utm_medium=et&utm_source=aboutdrive&utm_content=getstarted&utm_campaign=en_us)
* [Skype](https://www.skype.com/en/get-skype/download-skype-for-desktop/)
* [Viber](https://www.viber.com/download/)
* [Slack](https://slack.com/intl/en-bg/downloads/)
* [Chrome](https://www.google.com/intl/en_us/chrome/)
* [PostgresApp](https://postgresapp.com/downloads.html)
* [PgAdmin](https://www.pgadmin.org/download/pgadmin-4-macos/)
* [Docker](https://www.docker.com/products/docker-desktop)
* [Zeplin](https://zeplin.io/)
* [Adobe Acrobat](https://get.adobe.com/uk/reader/)
* [Postman](https://www.getpostman.com/)
* Adobe Photoshop - ask Tedi
* Adobe Illustrator - ask Tedi
* Adobe XD - ask Tedi
* MS Office - ask Tedi
* Sketch - ask Tedi
* [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12) - For React Native Development
* [Android Studio](https://developer.android.com/studio) - For React Native Development

# Terminal Setup
- **Catalina uses zh instead of bash.**

to switch between them:

`chsh -s /bin/bash` and `chsh -s /bin/zsh`

- **launch terminal**
- **Install vcprompt**
    - `$ mkdir bin`  
    - `$ curl -sL https://raw.githubusercontent.com/djl/vcprompt/master/bin/vcprompt > ~/bin/vcprompt`
    - `$ chmod 755 ~/bin/vcprompt`  
- **copy `.bash_profile`**
    - `$ curl -sL https://raw.githubusercontent.com/TwoGears/hakomo-guides/master/examples/.bash_profile > ~/.bash_profile`
        - or if you want to use the extended one with Ionic & Django:
    - `$ curl -sL https://raw.githubusercontent.com/TwoGears/hakomo-guides/master/examples/.bash_profile-lyubo > ~/.bash_profile`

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



# Command Line Tools
```$ gcc```  
then click install or get XCODE

# Homebrew
```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
$ brew doctor
```

# Other
- account in typingclub.com

# PIP and Python (not needed anymore)
- download https://bootstrap.pypa.io/get-pip.py to the desktop  
- ```$ sudo python ~/Desktop/get-pip.py```  
- ```$ sudo pip install flake8 virtualenv```  