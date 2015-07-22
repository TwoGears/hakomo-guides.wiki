###Sublime Text Plugins

All plugins are installed from [[Package Control]] by opening the Command Palette `CMD + Shift + P`, searching for the `Package Control: Install Package` command (type `install`), then typing the name of the package in the field and pressing `Enter`.   

**Check github/documentation pages for full installation instructions!**


#### 1. Linting
To use code [linting](http://stackoverflow.com/questions/8503559/what-is-linting) in ST, you need:
- **SublimeLinter** ([Github](https://github.com/SublimeLinter/SublimeLinter3)) ([Full documentation](http://sublimelinter.readthedocs.org/en/latest/index.html)): provides a framework for linting code. SublimeLinter does not do the linting itself; it acts as a host for linting plugins. The linting plugins themselves usually do not perform linting either; they just act as a bridge between the code you type in Sublime Text and the actual linter.

- **SublimeLinter-jshint** ([Github](https://github.com/SublimeLinter/SublimeLinter-jshint)): linter for Javascript. Requires `jshint` node package

- **SublimeLinter-html-tidy** ([Github](https://github.com/SublimeLinter/SublimeLinter-html-tidy)): linter for html files

- **SublimeLinter-flake8** ([Github](https://github.com/SublimeLinter/SublimeLinter-flake8)): linter for python. Requires `flake8` pip package

#### 2. Sidebar

- **SideBarEnhancements** ([Github](https://github.com/titoBouzout/SideBarEnhancements)): adds  ton of options in the right click context menu of the sidebar (Cut, Copy, Open in Browser, Open With, etc.)

- **SyncedSidebar** ([Github](https://github.com/sobstel/SyncedSideBar)): always highlights the current file, even expanding folders and subfolders to show the one you're editing

#### 3. Syntax

#### 4. Other

- **ColorHighlighter** ([Github](https://github.com/Monnoroch/ColorHighlighter/blob/master/README.md)): previews color values by underlaying the selected hex codes in different styles. Also works with less/sass variables and adds a color picker and color format converter to easily modify colors.
![](https://camo.githubusercontent.com/e13f5346a650e7e3fc2269fd4de3904d78c8fd1e/687474703a2f2f692e696d6775722e636f6d2f55506d456b30392e706e67)