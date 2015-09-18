### Learning:
- **About Ionic**
    - Intro: http://ionicframework.com/getting-started/
    - Docs: http://ionicframework.com/docs/
    - Forums
    - Blogs that write about Ionic:
        - http://www.joshmorony.com/category/ionic-tutorials/
        - http://mcgivery.com/
   - Usefull blog articles
        - Good Getting started tutorial: https://thinkster.io/ionic-framework-tutorial/
        - Comprehensive list of tutorials: http://mcgivery.com/100-ionic-framework-resources/
- **About Angular**
   - [[Angular]] section

#### CLI commands: 
- _To list all ionic commands_: `ionic`. 
- _To list all commands with useful information_: `ionic --help`
- _Start a new project_: `ionic start [appName] [starterTemplate]`
- _Start a development server with live reload_: `ionic serve`  
        - To start the server with android and ios copies: `ionic serve --labs`
- _List starter templates_: `ionic templates`  
- _Setup sass for the project_: `ionic setup sass`  
- _Add Crosswalk browser to android build_: `ionic browser add crosswalk`  
- _Generate splash screen and icon resources_: `ionic resources`  

        Put your images in the ./resources directory, named splash or icon.
        Accepted file types are .png, .ai, and .psd.
        Icons should be 192x192 px without rounded corners.
        Splashscreens should be 2208x2208 px, with the image centered in the middle.

- _Login to Ionic View service_: `ionic login`  
- _Upload app to Ionic View_: `ionic upload`  
- _Install cordova plugin_: `ionic plugin add [pluginName]`
- _Run app on device_: `ionic run [platform] --device`   
- _Build app_: `ionic build`
- _Save project state_: `ionic state save`
- _Restore project state_: `ionic state restore`
    
#### Project structure
- [TODO]

#### Gulp tasks
- [Example gulpfile.js](https://github.com/TwoGears/hakomo-guides/blob/master/examples/ionic/gulpfile.js)  

#### Debugging:
- **Fast** (in the beginning)
    - `ionic serve`
    - Chrome Developer Tools

- **Slow**
    - Run on emulator
        - Android
            - Android Studio emulator
            - Genymotion
        - iOS
            - iOS Simulator
    - Run on device
        - Android:
             - Install Android Studio https://developer.android.com/sdk/index.html
             - Open SDK Manager (`Android Studio -> Configure -> SDK Manager`
             - Install API 23, API 22, API 21
             - Connect the device
             - Add path variables to the Android Studio command line tools in your dotfiles (.bash_profile): 
          
                `export PATH="/Users/[username]/Library/Android/sdk/tools:$PATH"`  
                `export PATH="/Users/[username]/Library/Android/sdk/platform-tools:$PATH"`

#### Common problems:
- "No Content-Security-Policy meta tag found. Please add one when using the cordova-plugin-whitelist plugin." `[TODO]`      
    
#### Troubleshooting:
- Search Ionic forums: http://forum.ionicframework.com/
- Ionic github repo issues: http://github.com/driftyco/ionic/issues
- ngCordova issues: https://github.com/driftyco/ng-cordova/issues
- Google and stackoverflow