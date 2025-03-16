# Suggested contents

## 1. Overview -> To be renamed Introduction

The standard Cuis framework for building user interfaces is Morphic 3.
The classes provided by this framework are in the class category
"Morphic". What non-Smalltalk GUI libraries refer to as "components"
or "widgets" are called "morphs" in Cuis; therefore in the rest of
this book the terms Morph, widget, component are interchangeable.

There are many provided morphs that are subclasses of the class `Morph`
and it's easy to create custom morphs.

The primary way of organizing morphs is to create instances of `LayoutMorph`
and add submorphs to them.
Instances of `LayoutMorph` can be nested to achieve pretty much any layout.

## 2. Quick Start -> to be merge with Overview
_Written_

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

## 3. Layout components
_Written_

**Use the Quick Start example as the base theme for the chapter in
this section. If necessary elaborate a bit more the example**

A GUI is a place where several interactive and non-interactive
components are laid out together. Designing a new GUI starts by
thinking how to pack together its components. This chapter explain
how layout works in Cuis.

The object to design layout is the LayoutMoprh, it is indeed a Morph;
the direct consequence is that layout instances can be nested into
each others. The first things to examine is its hierarchy, in a
browser search for the LayoutMorph class Ctrl-f, then type in
LayoutM.

![Layout Hierarchy](layoutHierarchy.png "Layout hierarchy")

### Straighforward layout

Pack in row and column morph and observe. Write about the adjuster
morph too.

### Adjusting layout appearence

Color, gap, padding, border those are the attributes of layout morph.

### Customize layout

Adjust the specification to layout morphs.

_Let's find another example, a bit more complex, requiring subclassing_

## 4. What is a Morph after all?
_Written_

## 5. Handle user interaction

How should the user actions in the GUI be reflected in the underneath
model? How should a model be designed?

Starting with this chapter, we illustrate with a game design. What
about **memory color game**? A N x M grid of colored paired squares
the user needs to find.

This chapter present the use of layout, pluggedMorph, SystemWindow as
both the top level morph and model. Additional morph to consider: a
toolbar to start, reset the game; a status bar to inform on tuple
failure, success; a score moprh.

The game grows with the next chapter in design and features.

The game would grow in the following chapters with patterns as MVP,
Command and Tool and additional widget.

## 6. Design patterns for GUI

**Introduce the Presenter and Model to handle user interaction and to
keep the state**

If not carefully designed to separate responsibilities, a GUI
application code can quickly becomes a mess. In this chapter, we
present the MVP pattern to separate responsibilities between Model,
View and Presenter. It is a minimal approach on How to implement the
MVP pattern with Cuis.

In the game design is added a model and presenter to separate view,
model and user action in the presenter. The idea is to keep the game
features identical and focus on its internal redesign.


## 7. Which components? Where to find more?

**Back to more low level aspects**
Which widgets to use in the standard image? Where to find additional widgets?

In the game design, we introduce some use case of these additional
widget: scrollPane for the status bar, list morph, dialog to set game
preferences, etc.

## 8. Advanced design patterns in GUI

**Teach a few design patterns needed for any serious GUI development**

Advanced design patterns useful in GUI design: Tools, Command

In the game design, we introduce the undo/redo command pattern to
discard user action, and the tool to introduce different paradigm of
the game, for example n-tuple (not sure about this one as it can be
designed without the tool pattern)
