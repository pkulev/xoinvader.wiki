# Background

Background is a part of level, which scrolls at background. It represents current surroundings. Scrolling speed can alter through the course of the time, BG may loop through one repeating path a number of times and then advance to other.

## `Background` class

Inherits `Renderable` class and implements `get_render_data` method.

Stores background chunks, current scrolling speed and loop status, provides methods to change them.

Implements `update` method, which updates current position of the BG scroll, taking in account the speed and loop flag.

## Background creation

Background may be generated procedurally, filled by hardcoded data, or loaded from a file.

## BG file
Syntax is the following: chunks are separated by lines containig the magic word `~-chunk-~`, followed by chunk name. First chunk in the file might not have this line at the start. Line length may vary, chunk length (in lines) may vary.

BG chunk loader reads this file and returns dict of name : lines structure.

If the background is wider than the screen, then it's truncated. If it's narrower, no special action is required.