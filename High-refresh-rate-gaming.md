# High frame rate gaming

_Contributed by Omnicydle_

## Explanation

When playing games in DOSBox, the effective maximum frame rate is normally
limited by the 70 Hz emulated VGA refresh rate. What you might not realise is that
behind the scenes many games are often producing frames at a higher rate than
this, especially on powerful machines, but you normally never get to see these
extra frames since they exceed the emulated display rate. In addition to games
simply running at a lower than possible framerate, this can lead to a
perception of stutter as temporally relevant visual information is discarded
without ever being seen.

DOSBox Staging provides an interesting facility to override the emulated video
frequency, allowing us to see these normally discarded frames. In fact, we can
set the emulated refresh rate as high as 1000 Hz, matching the tick rate of
DOSBox itself, ensuring every possible bit of information is presented.

This is interesting enough already, but where things get really interesting is
when you combine this with the legacy VFR (variable frame rate) presentation
method of classic DOSBox, and use a VRR (variable refresh rate) display. With
the VFR presentation method, only new frames are presented to the host, instead
of a frame for every cycle of the emulated VGA rate. In other words, instead
of seeing the emulated VGA rate, we are seeing the actual frame rate of the
game itself. On VRR monitors if this frame rate is below the max refresh rate,
the frames will also be synced to the display with no added host related
tearing introduced, and paced at the same rate they are being generated. We
have essentially removed the emulated VGA layer from the equation in terms of
user experience, and made it as though DOS programs are VRR capable.

Now it is important to understand that most DOS games were not running synced
to the display to begin with, and there's nothing we can do here is going to
change that as it's simply how these games were programmed. That means there
will still be imperfections in terms of tearing in many games even with this
method, but since the video rate is now much higher, visible tearing should be
greatly reduced compared to standard rates!

It is also important to understand that not every game needs this enhancement.
In fact, it may cause problems with some games that are aware of and make use
of the standard VGA refresh rate, with such games appearing to run too fast, or
obviously failing in some other way. However, many games, especially 3D games,
will see a big improvement using this method. A good example is Dark Forces
which normally has a regular stutter that can be seen very easily by standing
in place and turning at a constant rate. This game actually wants to run at
~73fps, 3fps over the standard VGA rate. Running at 1000Hz allows us to play
this game with perfectly smooth frame pacing on a VRR display, as the normally
discarded frames are now delivered and synced to the host display. Other good
examples are games like System Shock, TIE Fighter, and Descent to name just a
few, where the unrestricted VGA rate will allow for generally smoother
gameplay and reduced tearing.


## The method

Once you have a working config for general use, create an additional config file
(for example `hfr.conf`) that contains just the relevant settings. You can
then create a new DOSBox shortcut that applies these settings at launch. On
Windows this would look like `dosbox.exe -conf hfr.conf`.

Contents of conf file:

```ini
[sdl]
vsync = false
presentation_mode = vfr

[dosbox]
dos_rate = 1000

[mouse]
dos_mouse_immediate = true
```

Explanation of settings:

- `vsync = false` — Vsync is disabled so that we don’t get blocking if
  incoming framerate exceeds the max refresh rate. DOSBox Staging has a
  built-in vsync pacer that will intelligently drop frames to prevent
  blocking, but my particular monitor works just fine in VRR without vsync so
  I haven’t felt the need to use this feature. If your display requires vsync
  be enabled to work optimally in VRR, you can skip this setting and see how
  the vsync pacer works out for you.

- `presentation_mode = vfr` — The presentation mode is being forced to VFR
  (variable frame rate). DOSBox Staging will normally default to CFR mode
  (constant frame rate) on VRR displays, which in this case would result in
  1000 FPS being sent to the host display, nullifying the advantages of VRR
  displays for this use case.

- `dos_rate = 1000` — The emulated video card's refresh rate is being set to
  1000 Hz to achieve 100% delivery of video buffer updates.

- `dos_mouse_immediate = true` — Depending on your sensitivity, one additional
  benefit you may perceive with this method is reduced input lag thanks to the
  higher frame rates. This setting seeks to maximizes this benefit by
  eliminating some otherwise existing mouse rate limitations.

### Additional notes

If maximising the unique benefits of VRR is important to you, from here it’s
just a matter of adjusting your DOSBox cycles to make sure games are running
fast enough to run at high frame rates, but not so fast that they are running
faster than the max refresh rate of your monitor. Increasing game resolution
will increase the CPU load and could be preferable to adjusting cycles if the
option is available.

Users of high refresh rate fixed frequency monitors will of course still see
benefits from running games at higher frame rates with this method; they will
still see some reduction of tearing and enjoy generally smoother gameplay.
Non-VRR users don’t have to be so mindful about keeping games running within a
certain FPS range, and will simply be able to enjoy the higher frame rates. To
be honest even as a VRR user myself, I typically don’t concern myself too much
with keeping games strictly running below max refresh at all times, and simply
enjoy the benefits of high frame rates, and have been doing so since before I
owned a VRR display.

