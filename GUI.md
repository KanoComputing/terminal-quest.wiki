## Outline

There are three main parts to the GUI of the application. 
![](http://developers.kano.me/images/beta133/terminal-quest.png)

The left side is the Storybook side, the right is the Terminal and the bottom is the Spellbook section.

### The Storybook class
[[images/storybook.png]]
This displays the narrative of the story, hints and any general explanation text. 

This is to separate the functionality of the terminal from any additional storyline. The idea is if a user then uses a normal terminal after playing the game, they will be used to the same output style and error messages.

### Spellbook
[[images/spellbook.png]]
Found under linux_story/gtk3/Spellbook.py
This is the bottom part of the screen that displays the commands available to the user.

### Terminal side
[[images/terminal.png]]
The terminal RHS is managed by two classes. 

The GUI is a VteTerminal with very few changes to the default (found under linux_story/gtk3/TerminalUi.py)

The functionality of the terminal is heavily managed by the Terminal class (under linux_story/Terminal.py). This is the main controller of the application. It gives:

 - full control over what commands the user can run
 - how the terminal behaves in response
 - sends messages to the other parts of the GUI to tell them how to behave
 - handles when the user gets XP

The Terminal class is inherited from the Cmd module. https://wiki.python.org/moin/CmdModule