###Useful Sublime Text Plugins

All plugins are installed from [[Package Control]] by opening the Command Palette `CMD + Shift + P`, searching for the `Package Control: Install Package` command (type `install`), then typing the name of the package in the field and pressing `Enter`.   

**Check github/documentation pages for full installation instructions!**

#### 1. Linting
To use code [linting](http://stackoverflow.com/questions/8503559/what-is-linting) in ST, you need:
- **SublimeLinter** ([Github](https://github.com/SublimeLinter/SublimeLinter3)) ([Full documentation](http://sublimelinter.readthedocs.org/en/latest/index.html)): provides a framework for linting code. SublimeLinter does not do the linting itself; it acts as a host for linting plugins. The linting plugins themselves usually do not perform linting either; they just act as a bridge between the code you type in Sublime Text and the actual linter.

- **SublimeLinter-jshint** ([Github](https://github.com/SublimeLinter/SublimeLinter-jshint)): linter for Javascript. 
    - Requires `jshint` node package

- **SublimeLinter-html-tidy** ([Github](https://github.com/SublimeLinter/SublimeLinter-html-tidy)): linter for html files

- **SublimeLinter-flake8** ([Github](https://github.com/SublimeLinter/SublimeLinter-flake8)): linter for python. 
    - Requires `flake8` pip package

#### 2. Emmet
- **Emmet** ([Github](https://github.com/sergeche/emmet-sublime)) ([Website](http://emmet.io/)) ([Full documentation](http://docs.emmet.io/)): a plugin for text editors helping you create CSS and HTML faster by using abbreviations to write common values saving ridiculous amounts of time along the way.
![](http://blog.generalassemb.ly/blog/wp-content/uploads/2013/11/sublime-text-3-emmet.gif)

 - [Emmet's hidden power features](http://jordanm.co.uk/2014/07/10/emmets-hidden-power-features.html) (Blog Post) 

#### 4. LESS
- **sublime-less2css** ([Github](https://github.com/timdouglas/sublime-less2css)): a plugin to compile less files to css on save. 
    - Requires `lessc` node package. 
    - Use [these settings](https://github.com/TwoGears/hakomo-guides/blob/master/examples/less2css.sublime-settings)
- **LESS** ([Github](https://github.com/danro/Less-sublime)): provides syntax highlighting for `.less` files.

#### 3. Django

- **Djaneiro** ([Github](https://github.com/squ1b3r/Djaneiro)): provides syntax highlighting, snippets and completions for django

- **Jinja2 Better Syntax** ([Github](https://github.com/kudago/jinja2-tmbundle)): adds support for jinja2 templates syntax

#### 4. Sidebar

- **SideBarEnhancements** ([Github](https://github.com/titoBouzout/SideBarEnhancements)): adds  ton of options in the right click context menu of the sidebar (Cut, Copy, Open in Browser, Open With, etc.)

- **SyncedSidebar** ([Github](https://github.com/sobstel/SyncedSideBar)): always highlights the current file, even expanding folders and subfolders to show the one you're editing


#### 5. Other

- **AutoFileName** ([Github](https://github.com/BoundInCode/AutoFileName)): autocompletes file names  

- **DocBlockr** ([Github](https://github.com/spadgos/sublime-jsdocs)): code completion for comment blocks.
    - auto-completes (on tab) `/**` to  

      ```javascript
      /**  
        * Without DocBlockr, Sublime Text will not auto-complete this sort of  
        * comment block.  
        */  
      ```

- **ColorHighlighter** ([Github](https://github.com/Monnoroch/ColorHighlighter/blob/master/README.md)): previews color values by underlaying the selected hex codes in different styles. Also works with less/sass variables and adds a color picker and color format converter to easily modify colors.
![](https://camo.githubusercontent.com/e13f5346a650e7e3fc2269fd4de3904d78c8fd1e/687474703a2f2f692e696d6775722e636f6d2f55506d456b30392e706e67)

- **FindKeyConflicts** ([Github](https://github.com/skuroda/FindKeyConflicts)): assists in finding key conflicts between various plugins.
    - Commands are in the `Command Palette`. Type `key conflicts` and choose.

- **Origami** ([Github](https://github.com/SublimeText/Origami)): a better way of handling layout (split panes) in Sublime Text.
    - uses `CMD + K` shortcut or Command Palette commands (typing `org` or `ori`, `origami` will find the commands)

- **JSCSFormatter** ([Github](https://github.com/TheSavior/SublimeJSCSFormatter)) ([JSCS website](http://jscs.info/)): autoformats javascript code according to JSCS configuration files.
    - Requires `jscs` node package
    - After installation, **[[if you have changed npm's directory for global packages|NodeJS and NPM]]** edit the User settings of the plugin `Preferences -> Package Settings -> JSCSFormatter` to change the `jscs_path -> osx` to `"/Users/{your username}/npm/bin/jscs"`: [example](https://github.com/TwoGears/hakomo-guides/blob/master/examples/JSCS-Formatter.sublime-settings). Also don't set `"format_on_save"` to `true`, because it's annoying (pops up an error message if you don't have a `.jscsrc` file and it doesn't matter what type is the file, like .py or whatever)
   - To use the formatter in a project, you have to have a `.jscsrc` file in the projects directory. Use [this file](https://github.com/TwoGears/hakomo-guides/blob/master/examples/.jscsrc) which is based on this [[JS Style Guide]]
   - To further clarify, read [this article](https://medium.com/@addyosmani/auto-formatting-javascript-code-style-fe0f98a923b8?__s=efwmbidfaepxijjtu7us) on medium.com about auto-formatting  

- **PlainNotes** ([Github](https://github.com/aziz/PlainNotes)): notes for Sublime Text  

- **PlainTasks** ([Github](https://github.com/aziz/PlainTasks)): todo lists for Sublime Text with lots of keybindings

#### 6. Themes

- **Predawn** ([Github](https://github.com/jamiewilson/predawn)):
  ![](https://camo.githubusercontent.com/dbffcaf6934a096a85b7ad2a6a9c5deb40835741/687474703a2f2f692e696d6775722e636f6d2f723642314578642e706e67)