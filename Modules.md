Modules are listed from top to bottom. [Geom](#geom) and [Red](./Red.md) are hidden by default - see [Red](./Red.md) for more information.

# Timer

<svg viewBox="0 0 1 1" xmlns="http://www.w3.org/2000/svg" style="width: 50px"><path d="M.5 0A.02.02 90 00.5 1 .02.02 90 00.5 0M.5.1A.4.4 90 01.5.9.02.02 90 01.5.1M.5.12A.02.02 90 00.5.88.02.02 90 00.5.12M.3.28A.02.02 90 01.7.72.02.02 90 01.3.28M.432.58.66.58C.69.58.69.58.69.55V.534C.69.504.69.504.66.504H.51V.34C.51.308.51.308.478.308H.464C.432.308.432.308.432.34V.58" fill="#aaa" /></svg>

The Timer module adds a digital timer that sits just underneath the analog clock.

### Usage
Press the Timer icon in the menu to enable or disable Timer.

**On** <br>
Timer will count up in modes of infinite (e.g. Masterpiece / HOST'S DECISION time setting) or unknown (e.g. Solo / DYNAMIC) duration. 

It also currently doesn't account for the length of the moderation phase when moderation is turned on, so let me know if this is an enhancement I should prioritise.

<hr>

# Koss

<svg viewBox="0 0 1 1" xmlns="http://www.w3.org/2000/svg" style="width: 50px"><path d="M.5 0A.02.02 90 00.5 1 .02.02 90 00.5 0M.5.1A.4.4 90 01.832.28L.66.28C.62.28.62.28.6.24.58.2.58.2.54.2L.46.2C.42.2.42.2.4.24.38.28.38.28.34.28L.308.28C.308.244.308.244.272.244L.192.244A.4.4 90 01.5.1M.5.38A.02.02 90 01.5.7.02.02 90 01.5.38M.42.46A.02.02 90 00.58.62.02.02 90 00.42.46M.724.396A.02.02 90 01.724.352L.796.352A.02.02 90 01.796.396L.724.396M.768.8A.4.4 90 01.232.8L.768.8M.887.6.887.4A.4.4 90 01.887.6M.113.6A.4.4 90 01.113.4L.113.6M.18.28.166.28A.4.4 90 01.18.26L.18.28" fill="#aaa" /></svg>

**! This tool has a cheat option. For more information, see [Red](../Red).**

The Koss module automatically grabs the canvas you have to memorize in Knock-Off mode and puts it where you can see it when it comes time to draw it.

### Usage
Press the Koss icon in the menu to enable or disable Koss.

**On** <br>
When Koss is activated, it will automatically add a [window-in-window](./Foundation.md) to the screen. The grabbed canvas will appear here.

**RED** <br>
When Koss is RED, the window-in-window will be removed. Instead, Koss will automatically add a low-opacity version of the drawing you're supposed to replicated directly under the canvas.

*Legal disclaimer: Kuixz does not support art tracing done by professionals for profit / clout. Tracing art will slow down the speed at which you learn how to draw properly. Use Koss judiciously.*

<hr>

# Refdrop

<svg viewBox="0 0 1 1" xmlns="http://www.w3.org/2000/svg" style="width: 50px"><path d="M.56.62c.038 0 .044-.006.044-.044v-.14h.068A.024.024 90 00.694.4L.516.188c-.008-.008-.024-.008-.032 0L.306.4a.024.024 90 00.022.036h.068v.14c0 .038.006.044.044.044m.34.165H.22a.4.4 90 00.56 0M.5.1A.4.4 90 00.184.746.035.035 90 01.22.712H.78a.035.035 90 01.036.034A.4.4 90 00.5.1m0-.1a.02.02 90 010 1A.02.02 90 01.5 0" fill="#aaa" /></svg>

**! This tool has a cheat option. For more information, see [Red](../Red).**

The Refdrop module adds floating reference images to the screen. Helpful if you don't have multiple monitors.

### Usage
Press the Refdrop icon in the menu to enable or disable Refdrop.

**On** <br>
When Refdrop is activated, it adds a drop zone to the bottom right. Files can be dragged and dropped into this zone to be added into a new [window-in-window](../Foundation/Inwindow.md). Clicking on this zone allows you to select a file using the native file browser for your OS.

<img style="width: 50px" src=".assets/ref-ul.png">
<br>
<br>

**RED** <br>
When Refdrop is RED, **you can still drag and drop images onto the drop zone**, but they will be underlaid with low opacity under the drawing zone instead. Additionally, a control panel opens on the bottom left. 
- The dot in the rectangle can be moved to reposition the reference.
- The arrow on the left controls whether the drawing covers the reference or the reference covers the drawing.
- The plus sign in the center recenters the refence.
- The slider on the bottom conrols the oapacity of the reference.

Finally, clicking on the drop zone now captures the current drawing and uses it as a reference. Again, **drag and drop is not affected**.

<img style="width: 50px" src=".assets/ref-ss.png">
<br>
<br>

**Off** <br>
Turning off Refdrop removes all references from the screen.

*Legal disclaimer: Kuixz does not support art tracing done by professionals for profit / clout. Tracing art will slow down the speed at which you learn how to draw properly. Use Refdrop judiciously.*

<hr>


# Spotlight

<svg viewBox="0 0 1 1" xmlns="http://www.w3.org/2000/svg" style="width: 50px"><path d="M.814.446.89.528.536.842.456.746a.02.02 90 01.358-.3M.248.202.274.178.318.212.28.248.248.202M.354.192.252.292.404.486.548.342.354.192M.5.1A.4.4 90 00.12.62L.31.42.372.486.168.72A.4.4 90 10.5.1M.5 0a.02.02 90 010 1 .02.02 90 010-1" fill="#aaa" /></svg>

The Spotlight module compiles a GIF that summarizes everything you responded to in the round.

### Usage
Press the Spotlight icon in the menu to enable or disable Spotlight. 
**Spotlight cannot be enabled or disabled during the album viewing at the end of each game.**

**On** <br>
Spotlight searches for any of your drawings or prompts and saves them (alongside the drawing or prompt that prompted yours) to a GIF.

At the end of the round, Spotlight adds a [window-in-window](./Foundation.md) to the screen containing its own icon. Pressing the icon will download your GIF.

Each frame of your GIF will look something like this:

![An example of a Spotlight frame](./.assets/spotlight-example.png)
(...but higher quality, of course)

**Your drawing or writing will always be on the right hand side**. Spotlight is built to save all your responses and highlight your performance - it shines the spotlight on **you**.

<hr>

# Scry

<svg viewBox="0 0 1 1" xmlns="http://www.w3.org/2000/svg" style="width: 50px"><path d="M.332.318l-.02.074-.066.008.064.026.014.066.022-.066.07-.014-.07-.02-.014-.074m.05-.106-.004.038-.034.016.038.006.018.034.002-.038.036-.018-.04-.004-.014-.034M.36.18A.02.02 90 01.64.68.02.02 90 01.36.18M.82.74.516.9A.4.4 90 00.82.74M.18.74a.4.4 90 00.304.16L.18.74M.498.098A.4.4 90 00.148.694l.122-.066a.32.32 90 00.46 0l.122.066A.4.4 90 00.5.1m0-.1a.02.02 90 010 1A.02.02 90 01.5 0" fill="#aaa" /></svg>

The Scry module shows you who isn't done drawing (or writing) yet.

### Usage
Press the Scry icon in the menu to enable or disable Scry. 

**On** <br>
Scry adds a (very thin) [window-in-window](./Foundation.md) to the screen that show all the players' avatars when the round begins.

This bar can be scrolled horizontally, and hovering over an avatar shows you the username of the user.

A user's avatar will have GREEN outline if they have pressed the DONE button, and RED otherwise.

Don't know what this information is good for, really. In the future, Scry might allow you the leader to kick slow players in the middle of the round.

<hr>
