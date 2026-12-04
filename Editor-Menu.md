# [Editor Menu](https://github.com/360900/tinkergame/wiki/Editor-Menu)
 
The Editor Menu is a small file selection requester that gives configuration options for the selected files. It can be opened
- from the "Edit config files" row in the Extras tab of the [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu),
- directly as [Start Menu](https://github.com/360900/tinkergame/wiki/Start-Menu)
- or via [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line).

Available options are:
- the selected files can be opened with a text editor *(see #texteditor)*
- the selected files can be hidden from the Editor Menu *(a hide file is created, which is then listed as well)*
- the selected files can be removed *(with confirmation requester)*
- the directory of the first selected file can be opened with the system file manager using xdg-open

![Editor Menu](https://github.com/frostworx/repo-assets/blob/master/pics/Editor-Menu.jpg)

# texteditor

If xdg-open is configured as `STLEDITOR` or if the configured editor is not found, **TinkerGame** tries to auto-configure an installed text editor.
*(it first tries 'xdg-mime query', then checks binary availability in this order: geany, gedit, leafpad, kwrite)*

If a [Help-Url](https://github.com/360900/tinkergame/wiki/Help-Url) is defined, it is opened automatically in the browser for the current SteamGame.
