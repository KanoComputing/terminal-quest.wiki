# Chapters

## Outline

The screen has a split screen, so half the screen is a terminal and the other side is a narrative of what is going on.
![](http://developers.kano.me/images/beta133/terminal-quest.png)

The terminal side is the part that the user can type in and it will react appropriately.
It also is the part which decides whether the user has passed that particular step.

## Example step
To write a step, you need to inherit from the Terminal class.
The Terminal class contains a lot of default behaviour, so if you want a very simple story, then you can simply fill in the static variables.

The following is a very simple example. The following class will start the user off in my-room, and only finish if the user types ls, otherwise it will print the hint "Type ls to look around".

```
from linux_story.Terminal import Terminal

class Step1(Terminal):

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

## Including colours in text

To include colours in the text, a system similar to the system used in make-snake was created.
Say we want to style the following text:

`"Hello my name is Caroline"`

An example of how we could style the text is the following:

`"{{rb:Hello my name is}} {{yn:Caroline}}"`

The curly brackets show which text the colour parameters should apply.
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


