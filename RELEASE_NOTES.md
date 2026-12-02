# AgentTweaker v1.2.4 — rules that keep their priority, a helper you can see, and an update you cannot miss

**AgentTweaker is a free Windows tool that shows how your PC is built and helps you tune it. 1.2.4 comes from one
day of reports on Discord. One tester's Discord kept running at High although its every-start rule said Normal: the
helper set a rule once and never looked at the priority again. It now keeps it. Another found AgentTweaker in Task
Manager without a window and did not know what it was: Home now says when the helper runs and for which programs,
and can switch it off. And because new downloads were started and then used without updating, a new version now
asks to be installed when it opens. Version 1.2.3 made Home's device plan move network adapters with RSS and ended
the restarts between Optimizer tests; versions 1.2.1 and 1.2.2 fixed the plan for games that load every core or
hardly any; everything 1.2.0 added (the three guided steps on Home, Gaming Power, Share my setup) is listed below.
As before, you see and confirm every change, and every change can be undone.**

## Fixed in 1.2.4

- **CPU Affinity: a priority from an every-start rule did not hold.** Reported by a tester: Discord had a rule with
  priority Normal and still ran at High. The helper applied a rule when the program appeared and checked it again
  during the first half minute, but only the cores. A program whose priority changed afterwards kept it, and a
  process that already had its cores from the program that started it was never given the rule's priority at all.
  The helper now compares the priority of every running program of a rule each time it looks, and sets the rule's
  priority again when it is no longer in place; the log says so. A rule of Normal or lower is a ceiling: a program
  that puts itself below it is left alone (browsers run the processes of background tabs at Low, and raising those
  again and again would take processor time from the game). A rule above Normal is kept exactly. A program that
  refuses the priority, as games with anti-cheat do, is not asked again.
- **CPU Affinity: a process that started later got no rule while every listed program was running.** Once all
  programs of the rules ran, the helper stopped looking at the list of running programs and only waited for one of
  them to close. Discord and browsers start new processes all the time; those kept whatever they started with. The
  helper now looks every 30 seconds while any program of a rule runs.

## Changed in 1.2.4

- **The helper gives way to everything else.** It runs with low priority now, so its look at the list of running
  programs happens only on a core that has nothing more important to do. It still reads only that list (names and
  priorities) and opens a program only to apply a rule. One look took under 2 ms of processor time on my PC with
  165 programs running. The sentence "while all of them run, it does nothing at all" is gone from the page, the
  confirmation and the task's description, because it is no longer true: it looks every 30 seconds.
- **Home: "Running in the background".** While the helper runs, or is set up to start when you sign in, a card on
  Home says so: what it is, for which programs it applies rules, that it has no window and no tray icon and shows up
  in Task Manager as a second AgentTweaker, and since when it runs. **Manage rules** opens CPU Affinity's **Every
  start** tab; **Switch off…** removes every every-start rule and the helper after one question that lists them.
  The card is not there while nothing runs in the background.
- **A new download asks to be installed when it opens.** Until now a banner at the top offered **Install…** or
  **Update…**, and it was overlooked: people went on working in a copy that was not installed while the installed
  one and its helper stayed on the old version. Now a window in the middle of the screen asks right at the start:
  **Update now** when an older version is installed, **Install now** when none is, and **Open the installed
  version** when you started an old copy and a newer one is installed. **Not now** leaves everything as it is, and
  the banner stays. In a window with administrator rights this question is the installation's own confirmation and
  shows what is copied where; without them Windows asks for those rights next, and the confirmation comes after.
  Nothing is asked when the same version is installed already.

## Fixed in 1.2.3

- **Home: a network adapter that stayed on Core 0 although the plan moved it.** Seen on a tester's PC with an Intel
  I211: after the restart five of six devices were on their new cores, and Recovery said **Not confirmed** for the
  whole change. The adapter's driver uses RSS and places one interrupt for each processor RSS may use, whatever rule
  is stored for the device. The plan now also sets the adapter's RSS processors, with Windows' own RSS setting (what
  `Set-NetAdapterRss` writes): the first and the last processor RSS may use are the new core, and one processor at
  most. On that PC all of the adapter's interrupts then sat on the one core the plan chose, and every change on
  Recovery was green. The adapter restarts as soon as you apply the plan (the connection drops for a few seconds);
  the review says so. An adapter without RSS, or with RSS off, is moved by its rule alone, as before.
- **Recovery: "Changed by something else" on the wrong change.** Seen on a second tester's PC: a core for the
  graphics card, then another, then a third; later something outside AgentTweaker put the second value back. The
  first change stayed red for days (expected its own value), and the third, whose value was really gone, said
  **Applied**. A setting is now judged on the last change that wrote it. At every start AgentTweaker looks again at
  where devices work (their interrupt rules and a network adapter's RSS): a value something else changed since is
  reported on the change that set it last, and an entry that was red for a value that is in place again turns green.
- **Recovery: a change that was "Not confirmed" stays red no longer once it holds.** It was judged once, after its
  restart, and then stayed red until it was undone. It is looked at again at every start.
- **Recovery: the reason of "Not confirmed" named one processor where there were several.** It said "9 of 10
  interrupt messages are assigned to CPU 0" for an adapter whose messages were on seven processors. It now names all
  of them, and says when a driver spreads them itself and a restart will not change that.

## Changed in 1.2.3

- **"Allow changes" is on when AgentTweaker starts with administrator rights.** Until 1.2.2 it had to be turned on,
  with a confirmation, at every start. Three testers asked for this. What protects your PC is unchanged: nothing is
  written before you have seen it in the review and confirmed it, and everything can be undone. Without
  administrator rights AgentTweaker still only looks, and turning the switch off still stops every change.
- **The Optimizer restarts devices in place by default, for everybody.** Until 1.2.2 a test of four cores for one
  device needed about five restarts of Windows, unless **Expert options** was on and **Restart devices in place**
  was ticked at every start. It is now ticked from the start and no longer an expert option, for single tests and for
  several in a row. A test still names every device it restarts, with what you will notice (the screen goes black,
  the network drops), before you approve it. Untick it to use Windows restarts as before.
- **Several tests in a row: you choose how they measure.** New on the card **Tests in a row**: **Measurement**
  (automatic, or one measurement for every ticked test), **Compared on** (the value an option must be better on:
  the average, the slowest 1% or 0.1% of frames, ...) and **Options per test** (it was fixed at 4). With a
  measurement chosen, a device can be ticked that no unattended measurement fits, such as a USB controller.
- **Optimizer › Numbers: every other value at a glance.** The slowest 1% and 0.1% of frames and every other value
  a test measured were behind the **Show** box. They are now also listed under the table, with your current setting
  and every option, after the first measurement. They did not decide the test and are not double-checked.

## Fixed in 1.2.2

- **Home: "No plan from this recording" when the game hardly loaded the processor.** With a light game, a game
  limited by the graphics card, or a recording of the menu, no core reaches the load of a game core (the busiest
  core stays under 25%). Until 1.2.1 the plan stopped there and left every device where it was, on Core 0 too. It
  now moves them off Core 0 to the quietest cores, with a core each for the graphics card, the mouse and the
  network adapter. The plan says that such a recording shows no cores the game needs, and that a recording during
  a match may choose other cores.
- **Step 2 no longer says "Nothing to do" for such a recording** while step 3 has a plan. It says that the game
  hardly loaded the processor: it is probably limited by the graphics card, or it was the menu and not a match.

## Fixed in 1.2.1

- **Home: "Nothing to move: no core is free" while every device sat on Core 0.** The report came from a second PC,
  a Ryzen 7 9800X3D with nine devices on the Windows default. Apex Legends, kept off Core 0, loaded all seven other
  cores there, between 35% and 53%. By the rule of 1.2.0 each of them was a game core, so no core counted as free
  and the plan gave up, with 14.6% device work on Core 0. The plan now uses the game cores with the least load in
  that case. Core 0 still takes no device, and neither does the game's busiest core.
- **Graphics card, mouse and network adapter no longer share when only one or two cores are free.** In 1.2.0 they
  all went to the one free core together. Each now gets a core to itself, on the least-loaded game cores when it
  has to be. The other devices (sound, the other USB controllers) are light and share the next core.
- **The next recording does not move everything again.** Where game cores take devices, a core a device already has
  counts as 10 points less loaded, so a match that looks a little different does not ask for new moves.

## Changed in 1.2.1

- **The plan says first what is wrong.** Above the plan, Home now says how many devices work on Core 0 or have no
  core set, and how much of the recording Core 0 spent on device work. It says so from 2% on; about 1% is normal.
- **Without a core ranking from Windows, the table still has a Rank.** On that second PC Windows reported no
  ranking of the cores, although it has the same processor as mine, where Windows reports one. The ranking comes
  from the main board (on AMD: the BIOS settings **CPPC** and **CPPC Preferred Cores**). Without it, the table of
  cores ranks by your recording, the cores the game loaded most first, and says whose ranking it shows. The column
  is now called **Rank**.
- **A game that loads nearly every core.** The first line of a recording names the three busiest cores instead of
  listing all of them.

## New in 1.2.0

- **Home: "Your cores and games" in three steps.** Step 1, **Keep the game off Core 0**, is optional: it saves a rule
  that gives your game every core except Core 0 at every start. It is offered ticked from 12 game cores on, unticked
  from 7, and not at all below that, where a game would miss the core. Step 2, **Record while gaming**: start a
  match, click it, switch back to the game, and 1 to 2 minutes later you see how much the game loaded each core and
  how much device work each core had. Step 3, **Move the devices…**, puts the plan into one change that you review
  first and can undo on its own. Nothing moves until Windows restarts.
- **The plan follows fixed rules, on top of your recording.** The recording says which cores are free: not Core 0,
  where Windows does much of its own work, and not a core your game loaded heavily. No device that can be moved stays
  on another core. A device with no core set (the Windows default) counts as one that has to move, because its work
  can land on any core; on my PC nearly all of it landed on Core 0.
- **Graphics card, mouse and network adapter get a core each.** The graphics card, the USB controller your mouse is
  plugged into and the network adapter each get a free core to themselves, the quietest first. The other devices
  (the other USB controllers, sound) share the free cores that are left. Storage controllers, PCIe root ports and
  devices that are switched off are never moved.
- **Processors with two kinds of cores.** On an Intel processor with performance and efficiency cores, every device
  goes to a performance core; an efficiency core is used only when no performance core is free. On an AMD processor
  with 3D V-Cache on one of its two core groups (7950X3D, 9950X3D), the mouse goes to the V-Cache cores, where games
  run, and everything else to the other cores first. A free core that is close to the game's load is the last
  choice, and the plan says so when it uses one.
- **After the restart: "On the new cores:".** Home lists every moved device with its new core and how that is
  known. For most devices Windows reports the core itself. For one it does not report (a sound controller with an
  older line-based interrupt, typically), **Check with a 10-second trace** measures where its interrupts really
  run. A device that had nothing to do during the trace is called that, not confirmed.
- **Before and after.** Record again after the restart, and Home puts both recordings side by side: the game's load
  and the device work on the core that had the most device work before, and on every new core. It says what the
  counters show; whether the game feels smoother is for you to judge.
- **Power: Gaming Power, a power plan that comes with AgentTweaker.** While it is not on your PC, the Power page
  offers it with **Add and use…**, as one change you review. Undoing that change on Recovery puts your earlier plan
  back in use and removes Gaming Power. The **PC check** on Home has a new row, **Power plan**, marked not proven:
  it is my recommendation, not a measurement.
- **Home: Share your setup.** **Share my setup** builds a preview of three things: a picture, a short text and a
  data file with your processor, graphics card, memory, mainboard, Windows settings for games, the changes you made
  and the findings of the PC check. Your Windows name, the PC name, serial numbers, device ids, network addresses
  and file paths are taken out. Nothing is sent anywhere: **Save the 3 files…**, **Copy text** or **Copy picture**,
  and you decide where it goes.
- **Optimizer: every value a test measured.** The result's **Numbers** tab has a **Show** picker with every value
  the measurements recorded, not only the one the test was judged on. Another value is shown as **Also measured:**
  with a table and a chart, and with the warning that it was not double-checked and did not decide what was kept.
- **Optimizer: it asks before it restarts a device while a game is open.** A test that restarts devices in place
  (**Expert options**) looks for open games first and says **Close … first**: the game would freeze or lose its
  connection, and be measured along with the test. The list of games it knows is not complete.
- **Interrupts: Open the guided steps.** The page for one device at a time now points to Home's three steps for all
  devices at once.

## Changed in 1.2.0

- **Sound controllers are ordinary devices now.** Windows files the sound controller of a main board and of a
  graphics card ("High Definition Audio Controller") under System devices, so AgentTweaker treated it as an unknown
  system device and offered its core only with **Expert options**. It is now recognised by what it is. The Interrupts
  page offers it like a graphics card or a USB controller, and Home's device plan moves it.

## Fixed in 1.2.0

- **Network: driver settings can be changed.** In 1.1.0 Windows refused every change on Network › Driver settings,
  and with it the Optimizer's tests of a network card setting; nothing was changed and the page said so. The changes
  now go through. A change counts as in effect right away, where it used to wait for a restart: the card restarts
  itself, and the connection drops for a few seconds.
- **Recovery: a second core for the same device no longer reads as "Changed by something else".** If you picked a
  core for a device on Interrupts and later another one, the first change said **Changed by something else** after
  a restart. It now says that a later change set the same setting again, also for changes made with 1.1.0.

## What's in it

- **Home** — your PC at a glance: the **PC check** (power plan, graphics driver, interrupts, network power saving,
  overlays you switched off and more; every finding marked measured, documented or not proven), the live load of
  every core, **Your cores and games** (three steps that record your game and move your devices off Core 0 and off
  the game's cores) and **Share your setup**.
- **System** and **USB Map** — the processor, every graphics card and whether every device works; every USB
  controller with what is plugged into it and how fast, **Keep awake** for a device Windows should not switch off,
  and the switch for maker apps that install themselves.
- **Power** — your power plans as cards, what a plan does in plain rows, every setting, hidden ones too (those not
  on AgentTweaker's list need **Expert options** to change), backups, a comparison of two plans, and **Gaming
  Power**, the plan AgentTweaker brings along.
- **Interrupts** — which processor core handles one device: **Windows decides** or **Pick cores** on a map of your
  processor, and **Measure**, which shows which drivers keep the processor busy and where their work runs. For all
  devices at once, it points to Home's guided steps.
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

The device plan on Home is the one place with a fixed rule: keep devices off Core 0 and off the game's cores, and
give the graphics card, the mouse and the network adapter a core each. Where a game leaves too few cores free for
that, the game cores with the least load are used and its busiest core stays clear. It is my own rule from tuning
my PC and from InputLab, not something AgentTweaker measured to be better on yours. What it does measure is where the device work
was before and after. On my PC the work on Core 0 went from 10.3% to 0.9% of that core; whether a game feels
smoother with that, I cannot tell you from one evening.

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
- Done there for real, new in 1.2.0, the device plan: all eight devices were put back to Windows' default on
  Interrupts, then Apex Legends was recorded for two minutes in a match while EA Javelin ran. The plan for seven
  devices was written from Home and Windows restarted. Windows then reported six of them on their new cores; for
  the sound controller, a trace showed all 2,986 interrupts of its driver on its new core. A second recording put
  the device work on Core 0 at 0.9% of that core, down from 10.3%, and on the graphics card's new core at 8.9%, up
  from 0.2%.
- That second recording also found one core at 30% game load that had been at 25%, so it asked for two USB
  controllers to move once more. The rule that a free core close to the game's load is the last choice was added
  because of that, and has run in automated tests only since.
- Also done there for real with 1.2.0's test builds: two driver settings of the network card changed on the Network
  page and one changed and undone on Recovery, each read back, the connection down for a few seconds;
  **Share my setup** opened once; Gaming Power is the plan in use there, but it was imported by hand before this
  version.
- New in 1.2.4 and done for real on my PC, once: the window at the start (**Update now** from the unpacked
  download, with 1.2.3 installed and six every-start rules) and the update itself. Afterwards 1.2.4 was in
  `C:\Program Files`, its helper ran with low priority, and Home's card showed it. The helper's log then showed two
  Chrome processes that started later getting their cores, and 23 Chrome processes that Chrome itself runs at Low
  were left alone.
- Not seen with 1.2.4: a priority being set back. During a Discord call of 20 minutes all six Discord processes
  stayed at Normal on my PC, also with 1.2.3, so what put the tester's Discord at High is not known. The two gaps
  described above are closed and run in automated tests; whether one of them was his cause only his PC can say.
  Not clicked through either: **Install now** with nothing installed, **Open the installed version** from an old
  copy, the path through the Windows prompt in a window without administrator rights, and Home's **Switch off…**
  (it would have removed my own rules).
- New in 1.2.3 and done for real on one PC other than mine (Ryzen 7 5800X3D, Intel I211, Call of Duty): the device
  plan with a network adapter's RSS. Recorded, applied, Windows restarted; afterwards Windows reported all four of
  the adapter's interrupts on the chosen core, RSS on that one processor, and every change on Recovery green,
  among them the two earlier ones that had been red. Not done on a real PC: undoing that change, any other network
  adapter with RSS, and an adapter on a PC with more than one processor group (left to its rule alone).
- New in 1.2.3 and not yet done on a real PC: everything else in it. The new defaults of **Allow changes** and
  **Restart devices in place**, the choices for several tests in a row and the overview under Numbers run in
  automated tests only. Restarting devices in place itself was used on my PC with Expert options before; as the
  default for everybody it is new. The Recovery fixes were built from the second tester's journal and run in
  automated tests with its sequence of changes; what put his value back is not known.
- New in 1.2.2 and not yet done on a real PC: the plan from a recording in which the game hardly loaded the
  processor. It runs in automated tests, among them the 6,000 made-up PCs named below. A plan from the menu is
  only as good as the menu: it takes the devices off Core 0, but it cannot know the game's cores.
- New in 1.2.1 and not yet done on a real PC: the plan for a game that loads every core. It was built from the
  report of that second PC and runs in automated tests with its numbers, and in a test that plays through 6,000
  made-up PCs (4 to 24 cores, Intel with efficiency cores, AMD with two core groups, any load, any set of devices)
  and checks that no device is left on Core 0 and that a second recording asks for nothing more. Nobody has applied
  such a plan and restarted yet. Which devices count as light is a rule by kind of device, not a measurement:
  Windows refuses a recording per device while a game with anti-cheat runs.
- New in 1.2.0 and not yet done on a real PC: **Add and use…** for Gaming Power and its undo; saving the rule of
  step 1 from Home (my game's rule was made on CPU Affinity, and Home recognised it); the button **Check with a
  10-second trace** in the window (the same check ran against my PC's devices and a real trace outside the
  window); the Optimizer's **Show** picker and its warning about open games.
- The rules for Intel processors with performance and efficiency cores and for AMD processors with 3D V-Cache on
  one of two core groups have only run in automated tests with made-up processors. If you have one, I would like
  to hear what the plan proposes.
- New in 1.1.0 and not yet done on a real PC: the loaded-files check against a game (games with anti-cheat usually
  hide that list). No device that brings a maker's installer was plugged in, so whether such an installer really
  stays away is not checked; Microsoft does not document that setting, and the page says so. No queue of Optimizer
  tests has been started on a real PC.
- The fixes were seen on this PC, with two exceptions that run in automated tests only: the Interrupts row **not
  confirmed**, and the banner's sentence for a window without administrator rights.
- Still not done on a real PC: MSI mode, interrupt priority, battery values, switching the power plan, a change to
  a plan that is not active, undoing **Keep awake**, an Optimizer test through its double-check to the end, a
  window without administrator rights. Through the pages as reworked for 1.0.0, real changes of mine have now gone
  through Home, Interrupts, Network, Overlays, USB Map (maker apps), the Optimizer and Recovery; not yet through
  Power.
- Not tried: Intel and hybrid processors, two-CCD X3D processors, several graphics cards, Wi-Fi, laptops, Windows 10.

The full list is in the README on GitHub (**Tested hardware**, **Known limitations**, **Is it safe?**).

## System requirements

- Windows 11 or Windows 10, 64-bit (x64); tested on Windows 11 only. Self-contained: the .NET 10 runtime is
  included — unpack the zip, start `AgentTweaker.exe` and click **Install now** in the window that opens.
- **Unsigned.** On the first run Windows SmartScreen may say "Windows protected your PC" — click **More info → Run
  anyway**. With Smart App Control switched on, Windows blocks the app (there is no "Run anyway").
- Without administrator rights AgentTweaker only looks. A change needs them: click **Restart as administrator** at the
  bottom left (shown only while it runs without administrator rights). **Allow changes** is on by itself then (since
  1.2.3); turn it off to make sure nothing can be changed. Leave **Expert options** off unless you know why you want
  it.
- Recordings with Windows' event tracing (Interrupts, GPU Affinity, Network, Benchmark's **Driver activity** and frame
  capture) and PresentMon need administrator rights too. While a game with kernel anti-cheat runs (seen with Apex
  Legends and EA Javelin), Windows refuses these recordings: close the game first. Everything else is built to run
  without administrator rights, but so far it has only been tried with them.
- Automatic CPU rules set up one Task Scheduler task. It starts a small helper with full rights, as the Windows system
  account, whenever someone signs in, and applies your rules to matching programs of every account. Removing the last
  rule removes the task.
- From 1.2.3 or any earlier version, or a test build: close AgentTweaker, unpack the new zip, start its
  `AgentTweaker.exe` and click **Update now** in the window that opens. Your rules and your undo information are
  kept.

## Verify the download

- The zip's **SHA-256** is on the release page. Check it in PowerShell:
  `Get-FileHash .\AgentTweaker-v1.2.3-win-x64.zip -Algorithm SHA256`
- `BUILD-INFO.txt` names the version, the build time, the source fingerprint, the .NET SDK, the bundled .NET
  runtime and the obfuscation tool, and whether the unit tests passed.
