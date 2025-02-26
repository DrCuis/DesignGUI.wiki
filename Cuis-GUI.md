# Suggested contents

## Overview

The standard Cuis package for building user interfaces is Morphic 3.
The classes provided by this package are in the class category "Morphic".
What non-Smalltalk GUI libraries refer to as "components" or "widgets"
are called "morphs" in Cuis.

There are many provided morphs that are subclasses of the class `Morph`
and it's easy to create custom morphs.

The primary way of organizing morphs is to create instances of `LayoutMorph`
and add submorphs to them.
Instances of `LayoutMorph` can be nested to achieve pretty much any layout.

## Quick Start

Open a Workspace and execute the following expressions.

```smalltalk
box := ColoredBoxMorph new.
box color: Color pink.
box morphExtent: 200 @ 100.
box openInWorld.
```

This renders a pink rectangle.
Open the halo for this morph by holding down a key and clicking it.
The key to hold down depends on your platform.
It is the command key in macOS and the control key in other platforms.
Click the red button in the upper-left of the halo to remove the morph.

Rendering a single morph isn't particularly interesting.
Let's render some label, a text input, and a button
to implement a simple application.
In a new Workspace execute the following code:

```smalltalk
| view input greetingLabel button row |

view := LayoutMorph newColumn.

"Create a single-line text input.
 Using zero for the height causes it to calculate
 the minimum required height for a single line."
input := TextModelMorph withText: '' ::
    hideScrollBarsIndefinitely;
    morphExtent: 200 @ 0;
    wrapFlag: false.

greetingLabel := LabelMorph contents: '' ::
    color: Color red;
    font: FontFamily defaultFamilyAndPointSize bold.

"Create a button that when clicked execute
 the associated block of code"
button := PluggableButtonMorph
    model: [greetingLabel contents: 'Hello, ', input text, '!']
    action: #value.
button label: 'Greet'.

row := LayoutMorph newRow
    gap: 10;
    addMorph: (LabelMorph contents: 'Name:');
    addMorph: input;
    addMorph: button.

view
    padding: 20;
    addMorph: row;
    addMorph: greetingLabel;
    openInWorld
```

![Greeter morph](cuis-morphic-greeter.png)

Let's change the simple "Hello World" app we've built so it can be
inside a window that is opened from the World menu. In the previous
code, edit the end of the script to insert our view in a SystemWindow:

```smalltalk
[...]
view
    padding: 20;
    addMorph: row;
    addMorph: greetingLabel.

SystemWindow new ::
    addMorph: view;
    openInWorld
```


## Learn how to layout components

A GUI is a place where several interactive and non-interactive
components are laid out together. Designing a new GUI starts by
thinking how to pack together its components. This chapter explain
how layout works in Cuis.

_Let's find another example, a bit more complex, requiring subclassing_

## Useful design patterns for GUI

If not carefully designed to separate responsibilities, a GUI application code can quickly becomes a mess. In this chapter, we present the MVP pattern to separate responsibilities between Model, View and Presenter. It is a minimal approach on How to implement the MVP pattern with Cuis.

## Creating a Window

Let's change the simple "Hello World" app we've built
so it can be inside a window that is opened from the World menu.

TODO: Add steps here.

## What and Where?

Which widgets to use in the standard image? Where to find additional widgets?

## Advanced design patterns in GUI design

Advanced design patterns useful in GUI design: Tools, Command
