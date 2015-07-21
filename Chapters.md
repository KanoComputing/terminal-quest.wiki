## Story

Informally, the story is split into chapters (which are more related to the what was released in a particular update.)
 
The chapters are split into challenges, which is how we measure the user's progress. 

Within that are classes which I refer to as Steps. These Step classes control the story flow and fine tune behaviour of the app for that particular section of the story.

## Example step

To write a step, you need to inherit from a terminal class.

The terminals with commands specified in them are located in [linux_story/story/terminals](https://github.com/KanoComputing/linux-tutorial/tree/master/linux_story/story/terminals)  They are structured so for every new command, the user can also use the old commands (so when the user learns nano, they also can use every other command they've learnt.)  The order the commands (we've taught so far) are unlocked is: ls, cat, cd, mv, echo, mkdir, nano.

Say we want to use the most simple terminal, one that only allows the user to use ls.

The Terminal class contains a lot of default behaviour, so if you want a very simple story, then you can simply fill in the static variables.

The following is a very simple example. The following class will start the user in my-room and type out "Look around". It will finish if the user types ls, otherwise it will print the hint "Type ls to look around".

```
from linux_story.story.terminals.terminal_ls import TerminalLs

class Step1(TerminalLs):

    story = [
        "Look around"
    ]
    start_dir = "~/my-house/my-room"
    end_dir = "~/my-house/my-room"
    commands = ["ls"]
    hints = [
        "Type ls to look around"
    ]
```

For more detailed information about how to create chapters in Terminal Quest, there is some [documentation here](https://github.com/KanoComputing/linux-tutorial/wiki/Terminal-class-documentation) and the [current list of challenges here](https://github.com/KanoComputing/linux-tutorial/tree/master/linux_story/story/challenges).

## Including colours in text

To include colours in the text, a system similar to the system used in Make Snake was created.
Say we want to style the following text:

`"Hello my name is Caroline"`

An example of how we could style the text is the following:

`"{{rb:Hello my name is}} {{yn:Caroline}}"`

The curly brackets surrounds the text to be affected.
The letters before colon refer the colour and boldness respectively.
The colour parameters can take the following values, to represent the following colours.

```
pairs = {
   'r': 'red',
   'g': 'green',
   'G': 'light_green',
   'b': 'blue',
   'y': 'yellow',
   'o': 'orange',
   'w': 'white',
   'l': 'lilac',
   'c': 'cyan',
   'p': 'purple',
   'P': 'pink',
   'B': 'light_blue'
}
```
The bold value can be "b" or "n".
So the following string:

`"{{rb:Hello my name is}} {{yn:Caroline}}"`

will appear as the following:

[[images/coloured-text.png]]

where "Hello my name is" is bold and red, and "Caroline" is yellow and not bold.