# Keybinds

Tools are capable of registering custom keybinds.

Currently, the only tool to do this is Refdrop (in [Red](./Red.md) mode), 
which uses the arrow keys and shift + arrow keys 
to slightly nudge the reference image.

# Inwindows

<div style="width: 190px; height: 146px; position:relative;">
<div style="
    height: 40px;
    cursor: move;
    background-color: rgb(72, 29, 146);
    color: rgb(24, 2, 61);
    text-align: center;
    font-size: 36px;
    border-radius: 9px 9px 0px 0px;
    display: flex;
    align-items: center;
    justify-content: center;
    "><span>≡</span></div>
<div style="height: 106px; background-color: rgb(221, 221, 221);"></div>
<div style="
    width: 15px;
    height: 15px;
    z-index: 10;
    position: absolute;
    right: 0px;
    bottom: 0px;
    cursor: nwse-resize;"></div>
</div>

<br>

Cellulart uses floating window-in-windows to organise some of its content.

These windows can be moved around (by dragging the purple bit), 
and most of them can also be resized (by dragging the bottom right corner).

# StrokeBuffers

StrokeBuffers are a type of Inwindow 
that manage the sending of extra strokes 
(strokes not drawn by the user) 
to the server. 
A StrokeBuffer window must be manually closed when it is no longer needed.

Each StrokeBuffer contains:
- The final result it's trying to draw (top).
- The number of shapes sent to the server (the green number on the left).
- The number of shapes queued / generated (the grey number on the right).

When a StrokeBuffer is initialized with a dynamic queue, 
the sending and generation of shapes can be paused individually. 
Sending is initially paused, and generation is initially unpaused.

When a StrokeBuffer is initialized with a static queue, 
the button that pauses the generation of shapes will be removed.

You can close a StrokeBuffer window at any time. 
But, it can't be recovered. 
Closing a StrokeBuffer while its drawing is half-done is not a good idea.
