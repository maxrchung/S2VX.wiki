# Table of Contents
* [Introduction](#introduction)
    * [Rules and Background](#rules-and-background)
* [List of Commands](#list-of-commands)
    * [ApproachesColor](#ApproachesColor)
    * [ApproachesDistance](#ApproachesDistance)
    * [ApproachesThickness](#ApproachesThickness)

# Introduction
S2VX allows for a wide range of appearance configurability. This page lists and describes all the commands which you can find in the Editor's Command Panel. If there are no commands of a certain type, as is the case when starting a brand new story, a default command will be added under-the-hood automatically (these defaults do not show on the Command Panel).

![Editor Command Panel](https://i.imgur.com/LHWzo2u.png)

## Rules and Background
* All commands always require a StartTime, EndTime, Easing, StartValue, and EndValue.
    * [Easing](https://easings.net/) specifies the type of interpolation performed between StartValue and EndValue.
    * StartTime and EndTime are in milliseconds and correspond to the absolute time of the story. In other words, EndTime is **not ** the duration of which the command will last.
    * If a command is instantaneous, then the EndValue of a Command will be ignored.
    * StartValue and EndValues of multiple commands need not be continuous (i.e. you can have a command going from value A to value B and then a subsequent command starting from value C. It does not need to start from value B)
    * Overlapping commands are allowed but may result in unintended behavior
* There are different data types for Start/EndValue depending on the command. If a value is input which would exceed the precision of the underlying datatype (i.e. if you enter 9 or more decimal places for a floating point value), it will be rounded automatically. The format of each are as such: 
    * Float - Single-precision floating point: `x.y`
    * Vector2 - Single-precision floating point: `(x.y, z.w)`
    * Color - In RGB, single-precision floating point, range of values: `(0, 0, 0)` to `(1, 1, 1)`

# List of commands

### ApproachesColor
Value Type: Color

Specifies the color of approach lines only for **non-hold notes**.

### ApproachesDistance
Value Type: Float

Specifies the maximum distance of approach lines from their corresponding note or hold note. Approaches will first appear at this distance and move towards the note at a constant rate for the duration specified in [NotesShowTime](#notesshowtime). If set to a negative value, there will be gaps in the corners of the approach lines.

### ApproachesThickness
Value Type: Float

Specifies the thickness of the approach lines.  If set to a negative value, there will be gaps in the corners of the approach lines.