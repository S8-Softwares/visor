VISOR 1.0.1  (Windows 10 / 11, 64-bit)
===============================================

An overlay for Windows games: frame rate, frame time, processor, graphics,
memory, network and battery in one overlay, in four designs, on any corner of
any display. One file, no installer, nothing to keep beside it.

It reads what Windows and the graphics driver publish, so the same build runs
on AMD, NVIDIA and Intel, on a discrete card or an integrated one, on a desktop
or a laptop.


RUNNING IT
----------
Double-click Visor.exe. It can live in any folder: settings are kept in
settings.json beside the exe (or in %LOCALAPPDATA%\Visor when that folder is
not writable).

The normal build has eight pages:

  OVERVIEW       live readings, the overlay summary, and the first settings
  OVERLAY        placement, surface, and behaviour over the game
  METRICS        every reading, on or off, in the order you want
  APPEARANCE     skin, design, type, background colour, graphs and units
  HOTKEYS        the four global shortcuts and their defaults
  PERFORMANCE    sample rate, redraw rate, reset, and the session log
  COMPATIBILITY  automatic setup, the This PC report, fallbacks and full-screen help
  ABOUT          version, files, updates and Windows options

A diagnostics build adds a ninth page, Diagnostics, between Compatibility and
About. The normal release ends at About.

Every setting is saved immediately; there is no Apply button for settings and
nothing is lost when the window is closed. The preview on the right is the real
overlay, drawn by the same code that draws it over a game.

The bottom-right corner has a resize grip: drag it to resize the window,
double-click it to go back to the size the program opens at. The footer beside
it holds "Donate", which opens https://paypal.me/s8ann8 in your browser. There
is no account and no payment inside the program; the link is the whole feature.


THE OVERLAY
-----------
Four designs, chosen on the Appearance page:

  Overlay   tiles and a frame-rate graph in a rounded surface
  Bars      one bar per load, compact and quick to read
  Text Only mono rows with no background behind them
  Digital   seven-segment frame rate with a small stat grid

The overlay can go in any corner, on any display, at 50-200% size, at 30-100%
opacity, with one of four backgrounds (Overlay, Solid, Outline or None), square
or rounded corners, and a shadow. The type has its own Text size (50-150%)
under Appearance, Type; it also keeps a readable floor when the overlay is made
small, so the text does not shrink with it. The accent colour is yours; metric
groups keep their own colours (frame rate green, processor blue, graphics amber,
memory mint) unless that is switched off.

The overlay is a top-most window. Click-through passes the mouse and clicks to
the game, and it does not appear in Alt+Tab or on the taskbar. Windows can leave
it out of recordings and screenshots (Windows 10 2004 and newer; older builds
get the older blanking exclusion).


THE DESIGN STUDIO
-----------------
The Appearance page covers the common changes. The design studio goes further:
it is a local page with a Photoshop-style workspace for the overlay and for the
settings window itself. Open it from a command prompt:

  Visor.exe --designer

The page draws itself, so it needs no internet connection and no extra tool.
It keeps your last draft in the browser. Save writes design.json, ui.json and
design-assets in the Visor folder. The overlay and the open settings window read
them within a second.

A console opens with the address and the design folder, and the browser opens
at http://127.0.0.1:8787/ (or the next free port). The studio has layers, a
checkerboard canvas with rulers, a live preview, properties for the selected
layer and a preview switch for Overlay, Bars, Text Only and Digital. It edits
the surface fill (solid, gradient or none), border, radius, opacity, outer and
inner shadow, the font, size, weight and text shadow, every text colour and
group colour, graph colours, width and fill, a background image, a logo, the
overlay's width and padding, and a label for every metric. Images are uploaded
in the page and copied to design-assets; there is no other tool, package or
account.

The page has two documents. Overlay edits the game overlay. Program draws the
real settings window with all of its pages. Use the Page menu to choose a page,
then click any part: the window, the top bar, the sidebar, the nav rows, the
title, every card, row, button, toggle, slider, picker, value, note and label.
Row icons, metric icons and check marks, and the minimise, maximise and close
buttons are parts too. They are painted inside their parent, so they stay inside
it and the parent still owns the click; move, recolour, hide or type a
replacement glyph for them.

Drag any part to move it, drag a corner to resize it, or use the properties to
change its words, font, size, weight, fill, text colour, secondary colour,
border, corner, opacity, shadow or glow. Double-click a part to edit its text.
Hiding a part and resetting one part or the whole window are in the properties.

Program edits are saved in ui.json beside design.json. The open settings window
watches that file and applies the changes within a second; the next start reads
it too. The frame strips (chrome, sidebar, header, footer, page and preview) are
laid out by hand, so a move and a size both apply. The page and the preview take
whatever space the other strips leave. The window part sets the size the program
opens at. A shortcut or a tool that copies ui.json into the Visor folder is
enough; no server is needed. The check mark changes the mark's look only; it
does not change whether a metric is on.

Trying a change is safe: each document keeps its own undo history. Press Ctrl+Z
to undo and Ctrl+Y to redo. Ctrl+Shift+Z also redoes. The Undo and Redo buttons
at the top do the same. Undo changes the draft only; design.json and ui.json
change only when you press Save.

The server listens on 127.0.0.1 only and accepts no other host name. Each run
makes a secret token; the page receives it and sends it back with every call, so
another local page cannot save a design or upload an image. Save writes
design.json and the chosen style to settings.json (or in %LOCALAPPDATA%\Visor
when the program folder is not writable). A running overlay reads the new files
within a second; there is no restart. Reset Draft only edits the page; press Save
to apply it. --designerserver starts the same server without opening a browser,
optionally with a port:

  Visor.exe --designerserver 8787

When design.json exists, it is the authority for the overlay's look: fill,
colours, type, shadows, images and labels come from the design. The Appearance
page still owns the layout style, corner, size, position, opacity, click-through
and capture; its Overlay background colour applies only when no design.json
exists. The Metrics page still owns which rows are shown and their order. A
design label renames a row; it does not switch the row on. Delete design.json to
return to the look the Appearance page draws.


WHAT IT CAN SHOW
----------------
Frame rate, frame time, 1% low and session low.
CPU total, clock, temperature, package power and per-core load.
GPU load, temperature, hotspot temperature, board power, fan percentage, video
memory, video memory as a percentage, the adapter the game is actually using,
and the graphics API it presents with - DirectX 9-12, Vulkan or OpenGL.
Memory used and memory used as a percentage.
The game in front, the clock, session time, resolution, refresh rate, battery,
download, upload and free disk space.

Every row can be switched off. Hold and drag a row on the Metrics page to set
the order they are drawn in. A reading this PC cannot provide is an em dash,
never a zero dressed up as a measurement.

Appearance has two display-only switches: Fahrenheit for temperatures, and
network units in megabits or megabytes per second. They change the text on the
overlay; the session log always keeps Celsius and megabits per second.

Presets on the Metrics page: Minimal, Standard, Everything, Troubleshooting.
Troubleshooting includes the extra power, hotspot and fan sensors.


THE GPU IN USE, AND THE GRAPHICS API
------------------------------------
"GPU in use" names the adapter the game's 3D work is on, not simply the largest
card in the PC. Windows puts the adapter id in each GPU Engine counter, so a
laptop with two GPUs reports the one the game actually picked; on a card with no
counters it falls back to the adapter chosen at start-up.

"Graphics API" is read from the modules the game has loaded: d3d12.dll means
DirectX 12, d3d11.dll DirectX 11, d3d9.dll DirectX 9, vulkan-1.dll Vulkan and
opengl32.dll OpenGL. Nothing is injected and nothing is guessed from the exe
name. A game that blocks module enumeration, as some anti-cheat titles do,
shows "unknown"; the rest of the overlay keeps working.


FRAME RATE, AND WHERE IT COMES FROM
-----------------------------------
Windows does not publish another application's frame rate in the usual case.
Visor reads two sources itself, in this order:

  Built-in counter   the kernel's present count for the game's process, or for
                     the display source in exclusive full-screen, where the
                     game owns that source. No driver, no injection, no
                     administrator rights.

  RTSS               RivaTuner Statistics Server's shared memory, which is
                     what MSI Afterburner shows. It also covers borderless
                     games, where the desktop compositor owns the display
                     source and presents at the monitor rate.

With neither source, the overlay falls back to the display's refresh rate. That
is a ceiling, not a measurement, and the overlay marks it as Hz instead of fps.
The 1% low and session low stay blank in that state, because a low taken from
the refresh would be a made-up number. The Frame rate source picker on the
Metrics page can pin any of the three. The diagnostics log says which source
answered, and whether RTSS is missing, stopped, or running without an entry for
the game.

The source can be pinned on the Metrics page: Auto (built-in, RTSS, then
display), built-in only, RTSS only, or display only.


TEMPERATURES
------------
Processor temperature comes from the ACPI thermal zone, which most laptops and
some desktops publish. Most desktops do not publish one. On an AMD APU the
driver's PMLog block carries the processor die temperature, so a Ryzen desktop
still gets a reading through ADL without a driver or administrator rights.
NVIDIA GPU temperature comes from the NVIDIA driver directly. AMD GPU
temperature comes from ADL: old cards use its Overdrive5 reading, newer ones
Overdrive6 or OverdriveN. An integrated GPU shares the processor's die, so it
can also use the same zone.

AMD's PMLog block also supplies processor package power, GPU hotspot, board
power and fan percentage where the driver publishes them. Newer Radeon drivers
deprecate the old PMLog query; Visor falls back to the driver's share-memory
PMLog API, so the same sensors keep working. Older AMD cards can supply the fan
percentage and memory usage through Overdrive5. A Radeon HD 6000 has no hotspot
or board-power sensor, so those two stay blank on that card; its fan and memory
usage still come through Overdrive5. HWiNFO, when it is running, can supply CPU
package power, GPU hotspot, GPU power and GPU fan as well; its GPU hotspot is
kept separate from the normal GPU temperature.

Windows offers no user-mode CPU temperature API on an Intel desktop; reading
the processor's own thermal register needs a kernel driver, which this program
does not install. If HWiNFO (free) is running with Settings > Shared Memory
Support turned on, its CPU package temperature and video-memory readings are
used automatically. The overlay only maps HWiNFO's read-only sensor block, so
it still needs no administrator rights of its own. HWiNFO's free edition turns
shared memory off after 12 hours; restarting HWiNFO re-enables it.

Nothing here loads a kernel driver, which is why it works on locked-down PCs and
does not trip antivirus software.


GPU LOAD AND VIDEO MEMORY
-------------------------
GPU load comes from the "GPU Engine" performance counters that Windows 10 1709
and newer drivers publish, for AMD, NVIDIA and Intel, discrete or integrated.
The default is the load of the game in front; "Whole GPU" on the Metrics page
shows the busiest engine on the card, the same rule Task Manager uses, so two
engines are never added into a false 200 %. When no game is in front the whole
GPU figure is shown, so a working sensor does not look broken on the desktop.

On a PC with two GPUs, the name, memory total and load follow the card the
game's 3D work is on. The NVIDIA and AMD sensor libraries are asked only for a
card of that make, so a game on an Intel iGPU does not show the idle NVIDIA
temperature.

On a hybrid laptop with no game in front, Visor does not call the discrete
card's sensor library, so the card can stay asleep and save battery. Its
temperature shows a dash until a game starts; load and memory still come from
the Windows counters. An integrated card is polled normally because it shares
the processor die.

Video memory is the game's own use (local plus shared) against the card's
dedicated memory, which DXGI reports. When an older AMD driver publishes no
Windows memory counters, the card's own dedicated-VRAM query through ADL is
used instead, so a Radeon HD 6000 still shows usage. HWiNFO's GPU memory reading
is the final fallback. An integrated adapter with no dedicated limit shows its
use alone rather than a made-up total.


AUTOMATIC SETUP FOR THIS GPU
-----------------------------
At every start the app reads this PC's display adapter, its display resolution
and refresh rate, its driver and the sensor sources that answer, then chooses
the ones that work here: the Windows GPU performance counters, DXGI for the card
and its memory, NVIDIA's driver temperature, AMD's ADL temperature, load, CPU
temperature and VRAM usage, processor and GPU power, hotspot and fan sensors, the
ACPI thermal zone and, when it is running, HWiNFO's shared-memory sensors. Intel,
NVIDIA and AMD, discrete or integrated, new or old are all handled this way.

A source is only trusted after it returns a reading, not merely because the
counter exists: a GPU counter that opens but has no instance for this card, or a
thermal zone with no readable probe, is switched off. A driver library that
answers for any adapter in the PC is kept, so a laptop with two vendors still
gets both. The Compatibility page names what answered rather than leaving a dead
switch on.

The four shortcuts are checked as well. If another program already owns one,
automatic setup moves only that shortcut to the first free alternative
(Ctrl+Alt+F9, F11 or F12 in the same style); a shortcut that registers is never
changed.

The choice is the "Automatic setup" card on the Compatibility page. Changing
one of the source switches by hand turns the automatic choice off, so it never
undoes a deliberate decision. "Detect now" re-probes without a restart, and
turning "Auto-detect for this GPU" back on applies it again. An older card
(a driver before 2017, or a Radeon HD 5000-7000 / GeForce GTX 500-700) also
gets a slower 1000 ms sample and redraw on the first run, so the overlay costs
less on hardware that has less to spare.

With "Start with Windows" on (About page), this happens at log-in with the app.
To see the result without changing anything:

  Visor.exe --gpuprofile profile.txt


HOTKEYS
-------
  Ctrl+Alt+O   show or hide the overlay
  Ctrl+Alt+L   next design
  Ctrl+Alt+R   reset the counters
  Ctrl+Alt+B   borderless full-screen for a windowed game

All four are global and work while a game has the keyboard. Click a box on the
Hotkeys page and press a combination to change it; Escape cancels, Backspace
clears. A combination another program already owns cannot be registered and is
simply not active. The Restore button puts all four back to these defaults.


THE TRAY
--------
You can close the window to the tray; the overlay keeps running. The tray menu
shows the window, toggles the overlay, resets the counters, starts or stops the
session log and exits. Minimising keeps the window in the taskbar, so the
taskbar button still minimises and restores it; "Minimise to the tray" on the
About page hides the window (and its taskbar button) instead. Close to the tray,
start minimised, the tray icon and Start with Windows are there too.


RECORDINGS
----------
The overlay is an ordinary top-most window, so a display or monitor recording
shows it. "Hide from recordings" on the Overlay page asks Windows to leave it out
of capture APIs instead; with that on, a screenshot will not show the overlay
even while it is plainly on screen. The exclusion needs Windows 10 2004 or
newer; on older builds Windows uses the older exclusion, which blanks the
overlay in captures instead of removing it.

Record the display rather than a single game window: the overlay is its own
window, so a recorder's game or window capture only sees the game.


SESSION LOGGING
---------------
The Performance page can record a session to a CSV file and an HTML page. Press
Start recording, choose how often a row is written, and press Stop when you are
done; closing the app also closes both files cleanly. The default folder is the
folder the program is in, and Change folder picks another one for the next
session. If that folder is read-only, files go to Documents\Visor instead.

Both files have one row per chosen interval with time, frame rate, frame time,
1% low, session low, CPU load, clock, temperature and power, GPU load,
temperature, hotspot, power and fan, VRAM, RAM, the game and API, resolution,
refresh rate, session time, network rates, free disk space and battery state.
Missing sensors are left blank rather than written as zero. The CSV opens in a
spreadsheet. The HTML opens in any browser and shows the same rows as a clean
table.

Both files are deliberately independent of the display units: temperatures are
always Celsius and network rates are always megabits per second, so a file
recorded in Fahrenheit mode still compares directly with every other file.
Recording also keeps the sampler running while "Pause when hidden" has the
overlay off screen. The tray has the same start/stop command.


DIAGNOSTICS
-----------
The normal release does not have a Diagnostics page. The diagnostics build adds
one, between Compatibility and About, for a PC that misbehaves.

The checklist reads this PC and says, in plain words, what works and what does
not: Windows, the settings file, the overlay window, the capture exclusion, the
shortcuts, the frame-rate source, the GPU adapter and load, the temperatures,
the extra power and fan sensors, HWiNFO, the session log, the display, the game
in front and its display mode. "Check again" re-reads everything without a
restart. "Create report" writes one zip: the checklist, this PC's details, the
sensor report, every metric and the raw sample, one picture per design drawn
with this PC's own numbers, settings.json, diagnostics.log, crash.log, and the
last session CSV and HTML.

With "Include names and paths" off, the report replaces your user name, PC name
and profile path with %USER%, %MACHINE% and %USERPROFILE%. The game name and
the readings stay, because they are what the report is for.

diagnostics.log is written whether or not a report is made, one timestamped line
each, rotated at 1 MB, beside settings.json. At every start it records the
Windows build, the runtime, administrator or not, the display scaling, every
screen, every setting, the shortcuts, each graphics adapter with its LUID, the
GPU engine instances, the NVIDIA driver version and date when there is one, and
the full sensor profile, the Windows session type, HDR state, GPU scheduling,
Game Mode, the power plan and Visor's own memory use. While it runs it records
the game in front, the display and its refresh rate, the frame-rate source,
every shortcut, every overlay fault, why the overlay is hidden or shown, and one
beat a minute with the readings, the overlay's draw time, Visor's memory and
handle counts, and the sampler's own cost.


COMPATIBILITY
-------------
Windows 10 1809 or newer, or Windows 11, 64-bit. The exe carries its own .NET
runtime, so nothing has to be installed.

Everything is read through interfaces Windows has had for years: GetSystemTimes
and NtQuerySystemInformation for the processor, GlobalMemoryStatusEx for memory,
PDH performance counters for GPU load, video memory and the thermal zone, DXGI
for adapter names and dedicated memory, NVAPI for NVIDIA temperatures, AMD's ADL
for AMD temperatures, load, power, hotspot and fan sensors, and RivaTuner's
shared memory for the frame rate. Each source is optional and is probed at
start-up; the Compatibility page lists what answered. A damaged settings file is
replaced with defaults rather than stopping the program, and a sensor that fails
to open leaves its row at an em dash instead of taking the overlay down.

Windows may warn that the exe is unsigned the first time it runs: choose "More
info", then "Run anyway". The program needs no administrator rights, installs
nothing and does not inject into any game.

Limits:

  A full-screen exclusive game that bypasses the desktop compositor can hide
  any overlay, including this one. Use borderless or windowed full-screen; that
  is what every overlay needs.

  "Only over games" leaves the overlay off the desktop, in browsers and in
  ordinary windows. Games that run as an administrator are still covered, but a
  game in exclusive full-screen is not.

  A card whose driver publishes no GPU performance counters (some drivers older
  than Windows 10 1709) still reports its load through AMD's own library, so an
  old Radeon keeps a percentage; its video-memory figure can stay an em dash.
  Frame rate, processor and memory keep working. The Compatibility page names
  the source that answered.

  Laptops on battery may report a lower clock and a lower refresh rate. That is
  the hardware being honest, not a fault.

  Windows does not expose another process's frame rate in the usual case. The
  built-in counter covers exclusive full-screen; RTSS covers borderless games
  where the driver does not publish the game's own count.


IF THE OVERLAY IS NOT WHERE YOU EXPECT IT
-----------------------------------------
The overlay is kept inside the screen's work area - the desktop minus the
taskbar - and is drawn smaller when the chosen scale would make it wider or
taller than that area. A 200 % overlay on a 1366x768 laptop therefore comes back
smaller instead of hanging off the edge.

If you still cannot see it:

  Ctrl+Alt+O switches the overlay on and off, and shows it for a few seconds
  even when the settings window is in front.

  Overlay page, Display: "Follows the game" puts it on the monitor the game is
  on; a number pins it to one display.

  Overlay page, Corner and Nudge: the overlay is placed from the chosen corner
  of that display, so a large nudge moves it a long way.

  Overlay page, "Only over games" hides it on the desktop by design.

  Overlay page, Opacity: at a low value the overlay is faint over a bright game.


THE OVERLAY IS ON THE DESKTOP BUT NOT IN THE GAME
-------------------------------------------------
Open the Overview page and read "Game display". It shows the live state, or the
last game's state after you alt-tab:

  Borderless   the game is composited, so the overlay can be drawn over it
  Exclusive    the game owns the display, and no overlay can be drawn over it

Full-screen exclusive bypasses the desktop compositor. That is a Windows
limitation, not a setting: a top-most window cannot beat it without injecting
into the game, which this app does not do. Set the game to borderless or
windowed full-screen ("fullscreen windowed", "borderless windowed") and the
overlay follows. If a game offers no such mode, run it in a window. The
Compatibility page has a Full-screen games card: press Apply, then switch to the
game within six seconds, and its window becomes borderless. The log marks a game
whose Windows fullscreen optimizations are switched off, because that setting
makes a fullscreen game take the display for itself.

A game in true exclusive full-screen owns the display; changing its window
styles from outside cannot switch its swap chain, so no ordinary overlay can
cover it. Run the game in Windowed mode, then press Ctrl+Alt+B (the borderless
shortcut on the Hotkeys page) to turn that window into a borderless fullscreen
window: no border, no title bar, the whole monitor. The overlay stays visible,
and pressing the shortcut again puts the game back exactly as it was. This
changes only the game window's style and position, never its files, memory or
rendering. Some anti-cheat protected games may refuse the style change; the tray
reports what happened.

A game running as an administrator is still covered; a game in exclusive
full-screen is not.


UPDATES
-------
The About page has a one-click update. It reads the release feed, offers the new
build, downloads it and restarts into it. The archive is checked against the
SHA-256 in the feed before anything is replaced, settings.json is never touched,
and a failed update leaves the current build running. Nothing is checked or
downloaded unless the button is clicked, and no telemetry is sent.

The feed address is UpdateUrl in settings.json. The default is
https://s8-software.pages.dev/data/s8overlay.json, and a local path is accepted
too, which is how the updater is tested without a server. A feed without a valid
SHA-256 is refused rather than installed unverified.


FILES
-----
  Visor.exe           the program, with its runtime inside
  README.txt          the user guide
  settings.json       written beside the exe on first change
  design.json         saved by the design studio; overrides the overlay's look
  ui.json             saved by the Program document; overrides the settings window
  design-assets\      images uploaded in the design studio
  crash.log           only if something goes wrong; one line per fault, rotated
                      at 1 MB, so it can be sent on from a PC that misbehaves
  diagnostics.log     every start, probe and fault, rotated at 1 MB; included in
                      the support report

Command-line tools, for checking a PC without a mouse:

  Visor.exe --selftest <folder>
        samples the real PC for two seconds, writes report.txt with every
        sensor and metric, and renders each design with those numbers

  Visor.exe --shot <file.png> [style] [scale] [skin]
        renders one design with sample values

  Visor.exe --designer [port]
        starts the design studio and opens it in the browser

  Visor.exe --designerserver [port]
        starts the design studio without opening a browser

  Visor.exe --uidump <file.json>
        writes the shipped settings-window layout the Program document draws

  Visor.exe --overlaytest <file.txt>
        puts the real overlay window on screen for a second and reports the
        layered blit, the capture exclusion and the hotkeys

  Visor.exe --gpuprofile <file.txt>
        reports the adapter, display mode, driver, sensor sources and shortcut
        availability the automatic setup sees, without changing any setting

  Visor.exe --adltest <file.txt>
        reports whether AMD's ADL answered, and the temperature, load, VRAM,
        CPU temperature and power, hotspot, GPU power and fan it read

  Visor.exe --hwinfotest <file.txt>
        reports whether HWiNFO's shared-memory sensors are available, and the
        CPU and GPU temperatures and power, hotspot, fan and video memory it
        read

  Visor.exe --diagreport <folder>
        writes the same support report the Diagnostics page makes, without a
        mouse, and prints the checklist

  Visor.exe --logtest <folder>
        writes a synthetic session CSV and HTML, and checks both

  Visor.exe --apitest <pid> <file.txt>
        reports the graphics API detected for one running process

  Visor.exe --snap <file.png> [page] [skin]
        photographs one settings page

  Visor.exe --borderlesstest <pid>
        turns one process's window borderless and back, for checking the
        window-style change on a real window

  Visor.exe --updatetest <feed>
        reads a release feed and downloads and verifies its archive, without
        installing anything

  Visor.exe --updateinstall <zip> <folder>
        runs the installer script against a folder, for testing the swap


LICENSE
-------
Visor 1.0 and the Visor Android app are proprietary. Copyright © 2026 S8. All
rights reserved. You may not use, copy, change, share, sell or include any part
of either program, or its source code and artwork, in another product, without
written permission from S8. The full text is in LICENSE.

The program is given as it is, with no warranty. S8 is not liable for any loss
or damage that comes from its use.


VISOR
