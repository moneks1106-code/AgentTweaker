# AgentTweaker v1.1.0 — one-click install and update, overlays, maker apps, Optimizer queue

**AgentTweaker is a free Windows tool that shows how your PC is built and helps you tune it. Version 1.1.0 installs
and updates itself with one click, and adds a page for overlays, a switch for maker apps that install themselves and
an Optimizer mode that runs several tests one after another. It also fixes nine things, among them rows that said "not shown by Windows" and messages that kept
asking for a restart that had already happened. As before, you see and confirm every change, and every change can be undone.**

## New in 1.1.0

- **Install and update with one click.** Unpack the download and start `AgentTweaker.exe` from it. At the top of
  the window, **Install…** puts AgentTweaker into `C:\Program Files`, or **Update…** replaces the version that is
  there. It stops the helper for automatic CPU rules, copies and checks the files, starts the helper again and
  restarts from the new place. Your rules, undo information and measurements are kept; if a step fails, the version
  that was installed is put back. Nothing has to be copied by hand any more, also not for the next versions.
- **Overlays** (new page, under Settings) — what can draw over your games or record them, and what is on right now.
  Vulkan extras such as Steam's overlay and shader recording get **Turn off…**, through the off-switch each one brings
  itself. Windows' game recording gets one switch for the whole PC. Running overlay programs are listed with the
  place of their own switch; AgentTweaker does not change other programs' settings. A check that you start yourself
  reads which files are loaded in a running program and names the overlay files it knows. The **PC check** on Home
  says when something you switched off here is on again.
- **USB Map: Maker apps that install themselves** — one switch that stops Windows from running the setup programs a
  driver brings along. That is how the installer of a maker's app (Razer Synapse, for example) gets started when you
  plug a device in. Your devices keep their drivers.
- **Optimizer: Several in a row** — tick several settings or devices and review once. The tests then run one after
  another by themselves, each starting from what the ones before it kept. Every test double-checks its best result,
  so a queue keeps nothing a single test would not keep.

## Fixed

- **Interrupts: "not shown by Windows" is gone.** A core you set that Windows does not report used to get that one
  line, which read as if Windows could not find the device. The row now says what is known: **waiting for restart**,
  **can't be confirmed** (an older line-based interrupt, which Windows never reports) or **not confirmed** (Windows
  reports no core for it; **Measure** shows where it really runs).
- **Interrupts and GPU Affinity: a core set by another tool waits for a restart too.** AgentTweaker used to know about
  a pending restart only for its own changes. It now reads when the rule was written and compares that with the last
  Windows start.
- **After a restart, AgentTweaker checks the changes that waited for it as soon as it starts.** Until now that
  happened only when you opened Recovery, so Home and the banner over every page still said a change "takes effect
  only after a restart" right after you had restarted.
- **Optimizer: a finished test no longer says "Waiting for restart" for good.** It stops saying so once Windows has
  restarted. A test stopped with **Abort and restore…** while it waited for a restart now says that your settings
  are back after that restart, where it used to say they were back already.
- **Optimizer: after the restart the card says "Windows has restarted — press Resume to continue"**, where it used to
  ask for the restart again, and the option's row says it is ready to be measured.
- **Recovery: undoing a change brings the change before it back.** If you undid a change that had replaced an earlier
  one (switch something off, on again, then undo that), the earlier setting was in place again, but no entry was
  listed as active. It is **Active** again now, also for changes made with 1.0.0, and the PC check keeps watching it.
- **CPU Affinity: the helper's banner no longer says its state twice** ("Not running: Not running: …").
- **CPU Affinity: "Not set up" says what to do.** When AgentTweaker runs from somewhere else than `C:\Program Files`
  (the download folder, for example), it does not set up the helper from there. The message used to say only "start
  AgentTweaker from its folder in C:\Program Files"; it now points to **Install…** at the top of the window.
- **Home: the hint "Network power saving" says where the setting is.** "Windows may switch the adapter off" is the box
  "Allow the computer to turn off this device to save power" in Device Manager. The hint used to point to the
  Network page for it, where that box is only shown; driver settings such as Energy-Efficient Ethernet are the ones
  you change there.

## What's in it

- **Home** — your PC at a glance: the **PC check** (power plan, graphics driver, interrupts, network power saving,
  overlays you switched off and more; every finding marked measured, documented or not proven), the live load of
  every core, and **Record while gaming**, which shows the cores your game really uses and the devices that work on
  them.
- **System** and **USB Map** — the processor, every graphics card and whether every device works; every USB
  controller with what is plugged into it and how fast, **Keep awake** for a device Windows should not switch off,
  and the switch for maker apps that install themselves.
- **Power** — your power plans as cards, what a plan does in plain rows, every setting, hidden ones too (those not
  on AgentTweaker's list need **Expert options** to change), backups and a comparison of two plans.
- **Interrupts** — which processor core handles each device: **Windows decides** or **Pick cores** on a map of your
  processor, and **Measure**, which shows which drivers keep the processor busy and where their work runs.
- **CPU Affinity** — which cores a program may use: **Just this time…** for the running program, or **Every time it
  starts…**, which a small helper applies whenever the program starts, from the moment someone signs in. When a
  game refuses a hard affinity, it gets the same cores as CPU sets.
- **GPU Affinity** — where your graphics card's interrupts run, numbered core suggestions, **Test these cores** with
  the Optimizer, and a five-second check that says whether they run where you set them.
- **Network** — **Check my connection**: this PC, your router and the internet in one picture, where lag starts, and
  a timeline of every ping; the network card's driver settings, grouped by what they do.
- **Overlays** — what can draw over your games or record them, with a switch for what brings its own off-switch.
- **Benchmark** — **Measure Before**, change one thing, **Measure After**: a verdict in plain words with a chart and the
  statistics behind it, and PresentMon CSV import for your game's frame times.
- **Optimizer** — tries a few options one by one, measures each, and keeps one only when it is clearly better twice;
  otherwise everything goes back. **Several in a row** does that for several things after one review.
- **Recovery** — every power, USB, interrupt, network and overlay change, with the old values: undo one change or all
  of them. Changes to a program's cores are undone on CPU Affinity.

## Honest by design

AgentTweaker has no list of tweaks and promises no extra FPS. It offers only what it found on your PC, changes nothing
before you have seen the change and said yes, and calls a change done only when the value read back from Windows
matches. A single Before / After says **Looks better** or **Looks worse**, never more; only the Optimizer, which
measures twice, calls a setting better. The PC check says for every finding whether it is measured, documented or not
proven. The Overlays page never calls an overlay a fault: whether one costs anything on your PC is for **Benchmark** to
measure. On my PC no Optimizer test that ran to the end found an option that was clearly better, and that is a result
it is built to report.

## Tested hardware and limits

One PC: AMD Ryzen 7 9800X3D, NVIDIA GeForce RTX 5070, Killer E3100G 2.5 GbE, four AMD USB controllers, Windows 11 Pro
25H2, always with administrator rights.

- Done there for real, with the test builds before 1.0.0: plugged-in values of the active power plan changed and put
  back, **Keep awake** for 13 USB device entries, the interrupt core of 8 devices, in-place restarts of the graphics
  card and the network card. The CPU Affinity helper started by itself after each of 4 Windows starts, as the Windows
  system account, and set its cores on Apex Legends while EA Javelin ran.
- Done there for real, new in 1.1.0: Steam's overlay, Steam's shader recording and Windows' game recording switched
  off on the Overlays page; shader recording switched on again and that undone on Recovery; the maker-apps switch
  set to block and back to allow. Each step was read back from Windows afterwards.
- The update from 1.0.0 with six automatic CPU rules in place, with **Update…**: 1.0.0 was installed and its helper
  running, the new version was started from the Downloads folder. Afterwards 1.1.0 was in `C:\Program Files`, every
  file the same as in the download and changeable by administrators only, the helper ran from there, and all rules
  were kept. **Install…** on a PC without AgentTweaker, a failed step with its way back, and a window without
  administrator rights (the Windows prompt in between) have only run in automated tests.
- Also done there for real with 1.1.0: an Optimizer test of the graphics card's interrupt core across a Windows
  restart. The option was written, Windows restarted, **Resume** found it confirmed by Windows and measured it. The
  test was then stopped with **Abort and restore…**, and after a second restart Windows reported the original core
  again. The test was not run to its end: its double-check would have needed two more restarts.
- New in 1.1.0 and not yet done on a real PC: the loaded-files check against a game (games with anti-cheat usually
  hide that list). No device that brings a maker's installer was plugged in, so whether such an installer really
  stays away is not checked; Microsoft does not document that setting, and the page says so. No queue of Optimizer
  tests has been started on a real PC.
- The fixes were seen on this PC, with two exceptions that run in automated tests only: the Interrupts row **not
  confirmed**, and the banner's sentence for a window without administrator rights.
- Still not done on a real PC: a network card's driver settings, MSI mode, interrupt priority, battery values,
  switching the power plan, a change to a plan that is not active, undoing **Keep awake**, an Optimizer test through
  its double-check to the end, a window without administrator rights. Through the pages as reworked for 1.0.0, real
  changes of mine have so far gone through Overlays, USB Map (maker apps), the Optimizer and Recovery; not yet
  through Power, Interrupts or Network.
- Not tried: Intel and hybrid processors, two-CCD X3D processors, several graphics cards, Wi-Fi, laptops, Windows 10.

The full list is in the README on GitHub (**Tested hardware**, **Known limitations**, **Is it safe?**).

## System requirements

- Windows 11 or Windows 10, 64-bit (x64); tested on Windows 11 only. Self-contained: the .NET 10 runtime is
  included — unpack the zip, start `AgentTweaker.exe` and click **Install…** at the top of the window.
- **Unsigned.** On the first run Windows SmartScreen may say "Windows protected your PC" — click **More info → Run
  anyway**. With Smart App Control switched on, Windows blocks the app (there is no "Run anyway").
- AgentTweaker starts in view-only mode, every time. A change needs administrator rights and **Allow changes**: click
  **Restart as administrator** at the bottom left (shown only while it runs without administrator rights), then turn
  on **Allow changes**. Leave **Expert options** off unless you know why you want it.
- Recordings with Windows' event tracing (Interrupts, GPU Affinity, Network, Benchmark's **Driver activity** and frame
  capture) and PresentMon need administrator rights too. While a game with kernel anti-cheat runs (seen with Apex
  Legends and EA Javelin), Windows refuses these recordings: close the game first. Everything else is built to run
  without administrator rights, but so far it has only been tried with them.
- Automatic CPU rules set up one Task Scheduler task. It starts a small helper with full rights, as the Windows system
  account, whenever someone signs in, and applies your rules to matching programs of every account. Removing the last
  rule removes the task.
- From 1.0.0 or a test build: close AgentTweaker, unpack the new zip, start its `AgentTweaker.exe` and click
  **Update…**. Your rules and your undo information are kept.

## Verify the download

- The zip's **SHA-256** is on the release page. Check it in PowerShell:
  `Get-FileHash .\AgentTweaker-v1.1.0-win-x64.zip -Algorithm SHA256`
- `BUILD-INFO.txt` names the version, the build time, the source fingerprint, the .NET SDK, the bundled .NET
  runtime and the obfuscation tool, and whether the unit tests passed.
