#### Intro: http://ionicframework.com/getting-started/

#### Documentation: http://ionicframework.com/docs/

#### Learning:
- About Ionic
    - Docs
    - Forums
    - Blogs that write about Ionic:
        - http://www.joshmorony.com/category/ionic-tutorials/
        - http://mcgivery.com/
   - Usefull blog articles
        - Good Getting started tutorial: https://thinkster.io/ionic-framework-tutorial/
        - Comprehensive list of tutorials: http://mcgivery.com/100-ionic-framework-resources/
- About Angular
    [[Angular]]

#### CLI commands: 
To list all ionic commands, type `ionic`. 

To list all commands with useful information, add --help attribute: `ionic --help`
 
- **Start a new project**: `ionic start [appName] [starterTemplate]`
- **Start a development server with live reload**: `ionic serve`  
        - To start the server with android and ios copies: `ionic serve --labs`
- **List starter templates**: `ionic templates`  
- **Setup sass for the project**: `ionic setup sass`  
- **Add Crosswalk browser to android build**: `ionic browser add crosswalk`  
- **Generate splash screen and icon resources**: `ionic resources`  

        Put your images in the ./resources directory, named splash or icon.
        Accepted file types are .png, .ai, and .psd.
        Icons should be 192x192 px without rounded corners.
        Splashscreens should be 2208x2208 px, with the image centered in the middle.

- **Login to Ionic View service**: `ionic login`  
- **Upload app to Ionic View**: `ionic upload`  
- **Install cordova plugin**: `ionic plugin add [pluginName]`
- **Run app on device**: `ionic run [platform] --device`   
     
    - Install Android Studio https://developer.android.com/sdk/index.html
    - Add path variables to the Android Studio command line tools in your dotfiles: 
          
          `export PATH="/Users/[username]/Library/Android/sdk/tools:$PATH"`  
          `export PATH="/Users/[username]/Library/Android/sdk/platform-tools:$PATH"`

- **Build app**: `ionic build`
- **Save project state**: `ionic state save`
- **Restore project state**: `ionic state restore`
    

#### Common problems:
- "No Content-Security-Policy meta tag found. Please add one when using the cordova-plugin-whitelist plugin." `[TODO]`      
    
#### Project structure
- [TODO]

#### Troubleshooting:
- Search Ionic forums: http://forum.ionicframework.com/
- Ionic github repo issues: http://github.com/driftyco/ionic/issues
- ngCordova issues: https://github.com/driftyco/ng-cordova/issues
- Google and stackoverflow