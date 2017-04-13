### Welcome to the TICuare wiki!
**TICuare** is simple and customisable UI library.
It's designed for [TIC-80 - tiny computer by Nesbox](https://nesbox.itch.io/tic) and is based on library [Uare created by Ulydev](https://github.com/Ulydev/Uare) For that reason is its name a combination of these two projects.

# Specification

**Language:** _lua_

**Size:** (roughly) 
  - full version  = _17KB_ 
  - min version   = _11KB_
  - micro version = _9KB_

**! Micro version is NOT compatible with others!** It has its own names of symbols. (attributes,functions)
[More here](Micro)

# Features
Any UI component is defined by *element*. Elements can represent any UI component: icons, buttons, windows, scrollbars, etc. How elements looks and behaves, is defined by its _attributes_ which are keys in tables.
Elements can be styled, grouped and anchored together, also can contain a other content drawn by TIC API. Of course there are also interactions between elements and a mouse.

# Manual

[Home](Home)

[Setup](Setup)
- [Elements](Element)
  - [offset](Offset)
  - [border](Border)
  - [text](Text)
  - [colors](Colors)
  - [shadow](Shadow)
  - [drag](Drag)
  - [content and scrolling](Content)
  - [icon](Icon)
  - [callbacks mouse events](Callback)
- [Styles](Style)
- [Groups](Group)
- [Anchors](Anchor)
- [Visiblity and Activity](Visibility-and-Activity)
- [Priority order](Priority-order)
- [Removing](Removing)

[Examples](Examples)

Code snippets / extensions