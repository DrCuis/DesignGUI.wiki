# Suggested chapters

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

## Custom Morphs

It's easy to create custom morphs.
Just create a subclass of an existing morph class.
The implement the `drawOn:` method or add and layout submorphs.

Here's an example that draws a circle.
Making it a subclass of `BoxMorphs` gives it an `extent` instance variable
which specifies its width and height.

```smalltalk
BoxMorph subclass: #CircleDemo
    instanceVariableNames: 'radius'
    classVariableNames: ''
    poolDictionaries: ''
    category: 'Demo'

"instance methods"

initialize
    | diameter |

    super initialize.
    diameter := 200.
    self morphExtent: diameter @ diameter.
    radius := diameter / 2.

"This is required in order to use the drawing instance methods, such as
 circleCenter:radius:, that are defined in the AbstractVectorCanvas class."
requiresVectorCanvas
    ^ true

drawOn: aCanvas
    aCanvas fillColor: Color purple do: [
        aCanvas
            circleCenter: radius @ radius
            radius: radius
    ].
```

To render this, open a Workspace and evaluate `CircleDemo new openInWorld`.

## Event Handling

Let's explore how custom morphs can react to
mouse hovers, mouse clicks, and keystrokes.

Building on the previous example, here is a custom morph
whose color toggles between red and green each time it is clicked.

```smalltalk
BoxMorph subclass: #ClickDemo
    instanceVariableNames: 'color offColor onColor radius'
    classVariableNames: ''
    poolDictionaries: ''
    category: 'Demo'

"instance methods"

initialize
    | diameter |

    super initialize.
    offColor := `Color red`.
    onColor := `Color green`.
    color := offColor.

    diameter := 200.
    self morphExtent: diameter @ diameter.
    radius := diameter / 2.
    'Click the circle to toggle its color.' print.

requiresVectorCanvas
    ^ true

drawOn: aCanvas
    aCanvas fillColor: color do: [
        aCanvas
            circleCenter: radius @ radius
            radius: radius
    ].

"This enables the morph to handle mouse events such as button presses."
handlesMouseDown: aMouseEvent
    ^ true

mouseButton1Down: aMouseEvent localPosition: aPosition
    color := color = offColor ifTrue: onColor ifFalse: offColor.
    "This informs the morph to redraw itself
     so changes to its state are reflected."
    self redrawNeeded.
```

To render this, open a Workspace and evaluate `ClickDemo new openInWorld`.
Click the circle several times to toggle its color.

Now let's create a similar custom morph that toggles its color
based on whether the mouse cursor is hovering over it.

```smalltalk
BoxMorph subclass: #HoverDemo
    instanceVariableNames: 'color offColor onColor radius'
    classVariableNames: ''
    poolDictionaries: ''
    category: 'Demo'

"instance methods"

initialize
    | diameter |

    super initialize.
    offColor := `Color red`.
    onColor := `Color green`.
    color := offColor.

    diameter := 200.
    self morphExtent: diameter @ diameter.
    radius := diameter / 2.
    'Hover over the circle to change its color and unhover to change it back.' print.

requiresVectorCanvas
    ^ true

drawOn: aCanvas
    aCanvas fillColor: color do: [
        aCanvas
            circleCenter: radius @ radius
            radius: radius
    ].

"This enables the morph to handle mouse enter and leave events."
handlesMouseOver: aMouseEvent
    ^ true

mouseEnter: aMouseEvent
    color := onColor.
    self redrawNeeded.

mouseLeave: aMouseEvent
    color := offColor.
    self redrawNeeded.
```

To render this, open a Workspace and evaluate `HoverDemo new openInWorld`.
Hover onto and off of the circle to toggle its color.

One last event handling demo ... let's create a similar custom morph
that changes its color when a key is pressed.

```smalltalk
BoxMorph subclass: #KeyDemo
    instanceVariableNames: 'color radius'
    classVariableNames: ''
    poolDictionaries: ''
    category: 'Demo'

"instance methods"

initialize
    | diameter |

    super initialize.
    color := `Color yellow`.

    diameter := 200.
    self morphExtent: diameter @ diameter.
    radius := diameter / 2.
    'Move mouse over the circle and press r, g, or b to change its color.' print.

requiresVectorCanvas
    ^ true

drawOn: aCanvas
    aCanvas fillColor: color do: [
        aCanvas
            circleCenter: radius @ radius
            radius: radius
    ].

handlesMouseOver: aMouseEvent
    ^ true

mouseEnter: event
    super mouseEnter: event.

    Preferences at: #focusFollowsMouse :: ifTrue: [
        "This gives the morph focus when the mouse cursor is over it.
         It must have focus in order to receive key events."
        event hand newKeyboardFocus: self
    ].

"This enables the morph to handle key events if it has focus."
handlesKeyboard
    ^ self visible

keyStroke: aKeyEvent
    | character |

    character := Character codePoint: aKeyEvent keyValue.
    color := character caseOf: {
        [ $r ] -> [ `Color red` ].
        [ $g ] -> [ `Color green` ].
        [ $b ] -> [ `Color blue` ].
    }.
    self redrawNeeded.
```

To render this, open a Workspace and evaluate `KeyDemo new openInWorld`.
Hover over the circle and press the keys r, g, and b to change its color.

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
