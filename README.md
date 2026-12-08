# AgentTweaker

AgentTweaker is a free Windows tool that shows how your PC is built and set up for games (processor cores, graphics card, USB, network, power plan) and helps you tune it. It changes a setting only after you have seen the change and said yes, it can measure whether the change really helped, and it can undo every change it made.

Many tuning tools apply a fixed list of tweaks. AgentTweaker has none: it reads what your hardware and Windows report and offers only what exists on your PC. The **Optimizer** keeps a setting only when it has measured it clearly better twice. On my PC, no test that ran to the end found such a setting. That is a normal result: nothing helped measurably, and your original setting is put back.

I also make [InputLab](https://github.com/moneks1106-code/InputLab), the mouse and controller tester. I built AgentTweaker on my own gaming PC: AMD Ryzen 7 9800X3D, NVIDIA GeForce RTX 5070, Windows 11. So far, that is the only PC I have tested it on. It has been public since 1.0.0, so what it finds on yours will still be new to me. Please [tell me](#feedback).

**Version 1.3.1.** What changed in each version is on the [Releases](../../releases) page and in `RELEASE_NOTES.md` inside the download.

It is free and it stays free. If it helps you, you can [support it](#support); nothing is unlocked by that. Questions, results and quick help: the [InputLab Discord](https://discord.gg/3kEktvD4zm), which is for AgentTweaker too.

**Prefer to watch?** Here is the full video guide:

<p align="center">
  <a href="https://youtu.be/eB1nm0kngJg"><img src="https://img.youtube.com/vi/eB1nm0kngJg/maxresdefault.jpg" width="640" alt="Video: Most PC Tweaks Do NOTHING – This Free Tool Proves It | AgentTweaker (Full Guide)"></a><br>
  <a href="https://youtu.be/eB1nm0kngJg"><img src="https://img.shields.io/badge/Watch_the_full_guide-FF0000?style=for-the-badge&logo=youtube&logoColor=white" height="36" alt="Watch the full guide on YouTube"></a>
</p>

## Download and run

1. Get the latest `AgentTweaker-vX.Y.Z-win-x64.zip` from [Releases](../../releases), under **Assets** (not "Source code").
2. Right-click the zip, choose **Extract All**, then **Extract**.
3. Open the `AgentTweaker` folder that appears and double-click `AgentTweaker.exe`. You need Windows 11 or Windows 10, 64-bit (tested on Windows 11 only). Nothing else to install: it brings its own .NET 10.
4. A window opens and asks whether to install it: click **Install now**. (Since 1.2.4; the banner at the top of the window offers the same with **Install…**.) AgentTweaker copies itself into `C:\Program Files\AgentTweaker` and restarts from there; Windows asks for administrator rights once. The unpacked folder and the zip are no longer needed afterwards.

Why there: AgentTweaker changes settings with administrator rights, so its files belong where only administrators can change them. It works from any folder, but its helper (the small background part that applies automatic CPU rules) is set up only from `C:\Program Files`. You can also copy the folder there yourself; copy it, do not move it, because a moved folder keeps its old permissions.

Windows SmartScreen will probably say "Windows protected your PC" the first time. That is because the app is unsigned, not because something was found in it: click **More info**, then **Run anyway**. If Smart App Control is switched on, there is no "Run anyway"; see [Is it safe?](#is-it-safe).

AgentTweaker starts without administrator rights and then only looks: it changes nothing. To change something, click **Restart as administrator** at the bottom left (shown only while it runs without administrator rights) and **Yes** if Windows asks. With administrator rights **Allow changes** is on from the start (since 1.2.3); nothing is changed before you have seen and confirmed it. Turn the switch off to make sure nothing can be changed.

To update (since 1.3.0): when a new version is out, AgentTweaker says so when its window opens. Click **Update now** and it downloads the new version from this page, checks it, installs it and opens again as the new version; **Later** leaves everything as it is, and a banner at the top keeps the offer. You need the zip one last time to get 1.3.0; see [Is it safe?](#is-it-safe) for what the look for a new version sends.

With a zip instead, which always works: close AgentTweaker, unpack the new zip, start its `AgentTweaker.exe` and click **Update now** in the window that opens (or **Update…** at the top). It stops the helper, replaces the installed version, starts the helper again and restarts from `C:\Program Files`. Your rules, your undo information and your measurements are kept, and if a step fails, the version that was installed is put back. An older copy that you start by mistake later does not offer this: it points to the installed, newer one.

## What you get

Twelve pages in a sidebar, in five groups. Each page says in one sentence what it is for; technical detail is one click away.

- **Start**: **Home**, your PC at a glance. **Recommended setup** lists every step AgentTweaker recommends, counts how many are done on your PC and takes you to each one. The **PC check** looks at settings that are often tuned for games and marks every finding as measured, documented or not proven. **Your cores and games** records your own game in a match and then moves your devices off Core 0 and off the cores the game loads, in three steps; the graphics card, the mouse and the network adapter get a core each. **Share your setup** makes a picture, a text and a data file of your PC to post or send. Home reads; it changes something only in those three steps, each after your OK.

  ![AgentTweaker's Home page: four tiles, then the PC check with a label on every finding](images/home.png)

- **My PC**: **System** shows the processor, the graphics cards and whether every device works. **USB Map** shows what is plugged in where and how fast, can stop Windows from switching a device off to save power, and can stop maker apps from installing themselves when you plug a device in.

  ![The System page: cores, threads and cache as big numbers above a picture of the chip](images/system.png)

- **Settings**: **Power** explains your power plans, changes a setting or the active plan, and offers **Gaming Power**, a plan for gaming that comes with AgentTweaker. **Interrupts** shows which processor core handles each device and can give one a core of its own. **CPU Affinity** sets which cores a program may use, once or at every start. **GPU Affinity** shows which processor core handles your graphics card and tests whether another core is better. **Network** finds out whether lag starts in your PC, in your home network or at your internet provider. **Overlays** shows what can draw over your games or record them, and switches off what brings its own off-switch.

  ![The Interrupts page: devices grouped by kind with the core that handles each, next to a map of the processor](images/interrupts.png)

  ![The Network page: this PC, your router and the internet in one picture, and the connection check that finds where lag starts](images/network.png)

- **Test**: **Benchmark** measures before and after you change one thing. The **Optimizer** tries options one by one and keeps one only when it is clearly better twice; **Several in a row** does that for several settings or devices after one review.

  ![The Benchmark page: Measure Before, change one thing, Measure After, and the tests to measure with](images/benchmark.png)

- **Safety**: **Recovery** lists every change to power, USB, interrupt, network and overlay settings and undoes one change or all of them. Changes to a program's cores are undone on CPU Affinity.

More on each page under [Every page in detail](#every-page-in-detail).

## Before you change anything

What matters most, from my own PC and from the app's own notes:

- Start with the game. In AgentTweaker's words: "The biggest levers for input latency are in the game itself: NVIDIA Reflex (or AMD Anti-Lag), the game's own frame-rate limit instead of a driver limiter, and lower graphics settings."
- Measure first, with other programs closed: **Measure Before**, change one thing, **Measure After**. Two changes at once tell you nothing.
- Close games with anti-cheat before you measure on Interrupts, GPU Affinity or Network, or with **Driver activity** on Benchmark. While Apex Legends with EA Javelin ran on my PC, Windows refused those recordings.
- When AgentTweaker asks for a restart, use **Restart**, not **Shut down**: with Fast Startup, **Shut down** does not start Windows fresh.
- Leave **Expert options** off unless you know why you want it. It shows riskier, less tested options.

## Reading your result

- **One Before / After is a hint, not proof.** On my PC the same settings, measured twice in a row, came out "worse" 2 times in 16. So **Benchmark** says **Looks better** or **Looks worse** and asks you to measure Before again.
- **The Optimizer is stricter.** Every option is measured at least five times. One is kept only if it is at least 1 % better, two statistical tests agree, and a second round says the same while your original setting measures the same both times. Otherwise the answer is **Nothing kept**, and your setting goes back.
- **"No option was clearly better" is normal.** On my PC three Optimizer tests came to a result, and none found a better option. Of the other two, one was stopped early and one could not measure most of its options.
- **The PC check says how well each finding is backed:** measured, documented (by AMD, NVIDIA or Microsoft) or not proven. Treat "not proven" as a reason to test, not to change.
- **The built-in tests are test programs, not your game.** On my PC the **Smoothness test (graphics)** ran at about 7,800 frames per second in one session and 21,700 in another. Compare within one session. For your game, use PresentMon, a free tool that records a game's frame times, and import its CSV files on **Benchmark**.

And what the numbers are not: they come from Windows' own tools (event tracing, the processor's time counters, pings). They are not click-to-screen latency.

## Is it safe?

AgentTweaker is not a virus, not spyware and not a miner. It is a tuning tool, so it changes more of Windows than InputLab does. It changes only the settings in [the next section](#what-agenttweaker-changes-on-your-pc), only after you have said yes, and each with a way back. I use it on my own gaming PC.

Here is what stands behind that:

- **No telemetry. What leaves your PC: the pings you start** (and the name lookup, if you type a host name instead of an address), **and one question to GitHub when the window opens.** No tracking, no account, and it never opens a web page. Since 1.3.0 AgentTweaker asks GitHub which release is the latest each time its window opens, so it can tell you when a new version is out. The request names the program and nothing else: no version, no id, nothing about you, your PC or your measurements; GitHub sees the address it comes from, as every website does. The helper never asks. A click on **Update now** downloads that release from this page. To switch the look off, set the Windows environment variable `AGENTTWEAKER_UPDATE_CHECK` to `off`. **Check my connection** on the Network page pings your router and one internet server (1.1.1.1, unless you type another) ten times a second while it runs. **Network ping to your router** on Benchmark pings your router.
- **Administrator rights only when you ask, and nothing without your OK.** AgentTweaker starts without asking for administrator rights and can change no setting until you click **Restart as administrator**. With administrator rights **Allow changes** is on from the start (since 1.2.3; before, it had to be turned on at every start); every change is still shown first and written only after you confirm it. Turn **Allow changes** off and nothing can be changed. **Expert options** are off again at every start. The undo information lives in `C:\ProgramData\AgentTweaker`, which only administrators can change; if that folder is not safe, AgentTweaker stays view-only.
- **You see every change first.** For power, USB, interrupt, network and overlay settings, the review shows the current value, the new value and when it takes effect. **Apply changes** stays greyed out until you tick that you have reviewed it. The Optimizer lists the same for every option before it starts, and a queue of tests for every test in it. A change to a program's cores gets a confirmation of its own.
- **The old value is saved first, the new one is checked.** For power, USB, interrupt, network and overlay settings, the old values are on disk before the first write, or nothing is written. Every value is read back afterwards; if one does not match, what was written is put back. If AgentTweaker could not put a setting's old value back later, it does not change that setting. A program's old cores are kept in the window under **Changed since AgentTweaker started**, and the new ones end when the program closes.
- **It installs itself only when you click.** Started from a download folder, AgentTweaker asks whether to install or update itself (a window at the start, and a banner at the top) and does nothing until you confirm; **Not now** leaves everything as it is. It then copies its own folder into `C:\Program Files`, compares every file and checks that only administrators can change the copy. An update from inside the app (since 1.3.0) also starts only with your click on **Update now**: the download is checked against the SHA-256 GitHub holds for the file and unpacked where only administrators can change it, before the same steps run.
- **No driver, no service, one task only if you ask for it.** An automatic CPU rule sets up one Task Scheduler task. It starts a small helper with full rights, as the Windows system account, whenever someone signs in, and the helper applies your rules to matching programs of every account. Removing the last rule also removes the task.
- **Anti-cheat: I cannot promise anything, not even for the one I tried.** AgentTweaker has no driver and no in-game overlay, injects nothing, sends no input and never touches game memory. It reads a running game the way Task Manager does, and it changes only the game's cores and priority: when you click, or by itself at every launch if you made a CPU rule (the helper then keeps a wait-only handle on the game until it closes). The loaded-files check on **Overlays** also only reads, and only the program you pick after a click: it asks Windows for the list of files loaded in it. Games with anti-cheat usually hide that list, and the check has not been tried against a game yet. On my PC, EA Javelin (Apex Legends) refused the hard affinity, the priority change and event tracing; the same cores went through as CPU sets. Other anti-cheats have not been tried. Some report programs that access a game's process, and bans can come later. To be careful, change no cores or priority of a game with anti-cheat, and tweak and measure with the game closed. **Record while gaming** only reads the processor's time counters, as Task Manager does; it has recorded matches of Apex Legends on my PC while EA Javelin ran, on one evening.
- **It is tested.** The download is built by one script that first runs more than three thousand automated tests. Three internal security reviews looked at the code with administrator rights: one at the whole app in its first version, two at the helper. Some later changes had no review of their own, among them the rework of the pages for 1.0.0 and everything that is new in 1.1.0, 1.2.0, 1.2.1, 1.2.2 and 1.2.3.

Why Windows still warns: AgentTweaker is unsigned, for now. SmartScreen's message is about a missing certificate, not about anything found in the file, and it starts at zero again with every new release. If Smart App Control is in its enforcing mode on Windows 11, it blocks unsigned programs without a "Run anyway"; I do not recommend switching it off for this tool.

And you can check all of it:

- Compare the download's SHA-256 with the one on the release page. That is the exact file I uploaded.
- `BUILD-INFO.txt` in the folder names the version, the build time, a fingerprint of the exact sources, the .NET SDK and runtime, the obfuscation tool, and whether the tests passed.
- Drop the zip on [VirusTotal](https://www.virustotal.com) and let 70+ scanners look at it.
- Task Scheduler shows the helper's task, if you made a rule, in the folder `\AgentTweaker`.

## What AgentTweaker changes on your PC

By itself: nothing. AgentTweaker reads and measures, and after a Windows restart it checks the changes that waited for it. It changes Windows in the places below, each only after your OK, each with a way back.

| What | Where exactly | When | The saved original | The way back |
|---|---|---|---|---|
| Power plan values (plugged in and on battery), the active plan, a plan restored from your backup, and the plan **Gaming Power**, which AgentTweaker adds and removes again | Control Panel › Power Options, through Windows' own power API. Hidden settings that are not on AgentTweaker's list need **Expert options**. | Power (**Add and use…** for Gaming Power), the Optimizer | `C:\ProgramData\AgentTweaker\recovery`: a journal of every change, and each setting's value before AgentTweaker first changed it | Recovery: **Undo this change…** or **Undo all changes…** |
| "Allow the computer to turn off this device to save power" and "Allow this device to wake the computer" | Device Manager › Power Management, for a USB device or controller and all its parts, through `MSPower_DeviceEnable` and `MSPower_DeviceWakeEnable`. Windows may reset them when the device is plugged in again. | USB Map: **Keep awake**, **Don't wake the PC** and their opposites | the same journal | the same |
| Which processor core handles a device's interrupts, and their priority; with **Expert options** the interrupt mode (MSI) | Registry: `HKLM\SYSTEM\CurrentControlSet\Enum\<device>\Device Parameters\Interrupt Management\Affinity Policy` and `…\MessageSignaledInterruptProperties`. Graphics, network, USB and sound devices (other PCI devices only with **Expert options**); never storage or anything a disk depends on. Takes effect after a restart. | Interrupts, GPU Affinity, the Optimizer; Home's **Move the devices…**, which sets the core of several devices as one change | the same journal | the same |
| Whether Windows runs the setup programs a driver brings along (the way a maker's app installs itself) | Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Device Installer\DisableCoInstallers`. Microsoft does not document this value. It counts for devices Windows sets up from then on. | USB Map: **Block these installers…**, **Allow them again…** | the same journal | the same |
| The off-switch of a Vulkan extra (Steam's overlay, for example), and Windows' game recording for the whole PC | A Windows environment variable for all accounts, named by the extra itself (`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment`), and the policy value `HKLM\SOFTWARE\Policies\Microsoft\Windows\GameDVR\AllowGameDVR`. A game sees the variable once the program that starts it (Steam, for example) was restarted. Other programs' own settings are never changed. | Overlays: **Turn off…**, **Turn on again…**, **Allow again…** | the same journal | the same |
| A network card's driver settings (its Advanced tab in Device Manager) | Only settings and values the driver itself declares (maker-specific ones with **Expert options**); never speed and duplex, jumbo packets, the MAC address or a VLAN id. The card restarts: the connection drops for a few seconds. | Network › Driver settings; the Optimizer (wired cards) | the same journal | the same |
| The cores and the priority of a running program | Its processor affinity, CPU sets and priority. They end when it closes. Realtime priority is never offered. | CPU Affinity: **Just this time…**, **Apply profile…** | kept under **Changed since AgentTweaker started** | **Undo** there, or close the program |
| AgentTweaker's own folder in `C:\Program Files` | `C:\Program Files\AgentTweaker`: a copy of the folder you started it from, every file compared after copying. An installed version is replaced; the helper is stopped for it and started again. | **Install…** or **Update…** at the top of the window, shown only while AgentTweaker runs from another folder; **Update now** when a new version is out (since 1.3.0), which first downloads it into `C:\ProgramData\AgentTweaker\update` and removes that folder afterwards | the replaced version is kept until the new one is in place, and put back if a step fails | delete the folder (see "To remove AgentTweaker" below) |
| Automatic CPU rules and their helper | `C:\ProgramData\AgentTweaker\auto-affinity.json`, and one Task Scheduler task, `\AgentTweaker\Auto affinity`, that starts `AgentTweaker.exe --auto-affinity` as the Windows system account at every sign-in | CPU Affinity: **Every time it starts…**; Home, step 1: **Keep the game off Core 0** | nothing to save: the task is new | **Remove…** next to the rule on CPU Affinity › Every start; removing the last rule also removes the task |

If AgentTweaker is cut off in the middle of a change (a crash, a power cut), **Recovery** shows it as **Interrupted** and offers **Repair…**, which puts back every setting it may have touched. New changes wait until then.

While something you started runs:

- **Measure** on Interrupts, **Check now (5 s)** on GPU Affinity, **Driver activity** on Benchmark and the processor part of **Check my connection** record with Windows' own event tracing for the length of the check. They observe and change no setting.
- **Restart device (experimental)…** on Interrupts (with **Expert options**), and the tests of the Optimizer, restart a device's driver, as Device Manager does. For the graphics card the screen goes black for several seconds. Since 1.2.3 the Optimizer does this by default (**Restart devices in place**), instead of a restart of Windows after every option; a test names every device it restarts before you approve it. Untick it to use Windows restarts.
- **Check this program** on Overlays asks Windows for the list of files loaded in the one program you picked. It reads and changes nothing.
- The screen and the PC stay awake while a measurement or a change runs. A PresentMon copy you imported is started only while its SHA-256 still matches.

Files it writes: `C:\ProgramData\AgentTweaker` (undo information, Optimizer tests, automatic rules, logs, an imported PresentMon), `%LocalAppData%\AgentTweaker` (measurements, CPU profiles, power plan backups, an error log), the zoom level in `HKCU\Software\AgentTweaker`, and a report wherever you save one.

To remove AgentTweaker: click **Restart as administrator** (if you see it) and turn on **Allow changes**. On CPU Affinity › Every start, click **Remove…** next to every rule (if the page says **Damaged**: **Remove rules**). Click **Undo all changes…** on Recovery if you want everything back as it was. Close AgentTweaker, then delete `C:\Program Files\AgentTweaker`, and once you want nothing back, `C:\ProgramData\AgentTweaker`, `%LocalAppData%\AgentTweaker` and `HKCU\Software\AgentTweaker`.

What it never does: restart Windows by itself, start its window by itself, change the Windows timer resolution or Windows' TCP/IP settings (netsh, DNS, TCP/IP registry values), touch the BIOS, or send anything to the internet apart from the pings above (and the name lookup of a host name you type), the question to GitHub which release is the latest, and the download of a new version after your click on **Update now**.

On a laptop: AgentTweaker has not been tried on one yet. Power-saving settings exist to save battery; switching them off costs battery life and heat.

## Tested hardware

The one PC AgentTweaker has been tested on, and what ran on it for real:

| Part | Model | Tested |
|---|---|---|
| Processor | AMD Ryzen 7 9800X3D (8 cores, 16 threads) | Processor map and Windows' core ranking; automatic CPU rules on a game and desktop programs |
| Graphics card | NVIDIA GeForce RTX 5070 | Interrupt core changed and put back, each move confirmed by Windows; restarted in place six times; before AgentTweaker changed anything, a recording found all its interrupts on the core set for them |
| Network card | Killer E3100G 2.5 GbE, wired | **Check my connection**; an Optimizer test of 13 processor threads for its interrupts (none was better); with 1.2.0's test builds, two driver settings changed on the Network page and one changed and undone on Recovery, each read back |
| USB and sound | Four AMD USB controllers, two audio controllers, a keyboard, a microphone, a lighting controller | **Keep awake** for 13 device entries; interrupt cores of the controllers |
| Home's device plan (new in 1.2.0) | The graphics card, the network card, the four USB controllers and one audio controller | All put back to Windows' default, Apex Legends recorded for two minutes in a match, the plan for seven devices written, Windows restarted. Windows reported six on their new cores, a trace showed the audio controller's interrupts on its new core, and a second recording put the device work on Core 0 at 0.9% of that core, down from 10.3% |
| Power | The active power plan | Plugged-in values changed and put back; `powercfg` then showed the plan exactly as before |
| Overlays and maker apps | Steam's overlay and shader recording, Windows' game recording, the maker-apps switch | Switched off, on again and undone on Recovery; maker apps blocked and allowed again; each step read back from Windows afterwards |
| Optimizer across a restart | The graphics card's interrupt core | One option written, Windows restarted, **Resume** found it confirmed by Windows and measured it; stopped with **Abort and restore…**, and after a second restart Windows reported the original core again. Not run to the end of its double-check |
| Update | From 1.0.0 to 1.1.0 with six automatic CPU rules in place | **Update…** from a copy in the Downloads folder: afterwards 1.1.0 was in `C:\Program Files`, every file the same as in the download and changeable by administrators only, the helper ran from there and all rules were kept. The same again from 1.1.0 to 1.2.0: all 264 files the same as in the download, the helper running from there as 1.2.0, the six rules, the undo information and the recordings kept. A first **Install…** on a PC without AgentTweaker has only run in automated tests |
| Game | Apex Legends with EA Javelin | The helper set the game's cores as CPU sets at all 17 launches over 5 days, the last 2 with the helper as it runs now (a hard affinity and a priority change were refused); Windows refuses the recordings while it runs |
| Windows | Windows 11 Pro 25H2 | Every page drawn in light and dark; the helper as it runs now (as the Windows system account) started by itself after each of 4 Windows starts, and an earlier version, which ran as the signed-in account, after each of 11 |

All of that on one PC, always with administrator rights, with the test builds before 1.0.0 (the update, game and Windows rows: with 1.1.0 and its test builds; the device plan and the network card's driver settings: with the test builds of 1.2.0). So my own verification is one processor, one graphics card, one network card and one Windows installation.

## Known limitations

Changes

- Not yet done on a real PC, only in automated tests: the interrupt mode (MSI) and its message limit, and an interrupt priority. A network card's driver settings were changed for real on one card (three settings); in 1.1.0 Windows refused every such change.
- New in 1.2.0, **Your cores and games**: the device plan ran once for real, on my PC, from Windows' default to the restart and the recording after it. Its rule is fixed (no device on Core 0 or on a core the game loads heavily; graphics card, mouse and network adapter a core each): it is my rule, not a measured optimum, and I have no measurement yet that a game runs better with it. One recording is a snapshot, and another match can load other cores; the rule that a free core close to the game's load is the last choice, the rules for Intel processors with efficiency cores and for AMD processors with 3D V-Cache on one of two core groups, saving step 1's rule from Home, and the button **Check with a 10-second trace** in the window have only run in automated tests.
- New in 1.2.1, the device plan for a game that loads every core: when no core is free, or too few for the graphics card, the mouse and the network adapter to get one each, the plan uses the game cores with the least load; Core 0 and the game's busiest core take no device. It was built from one report from a second PC (a Ryzen 7 9800X3D on which Apex Legends loaded all seven cores outside Core 0 and 1.2.0 said "Nothing to move"), and it has only run in automated tests: with that PC's numbers, and in a test that plays through 6,000 made-up PCs. Nobody has applied such a plan and restarted yet. Which devices count as light (sound, the other USB controllers) is a rule by kind of device, not a measurement, because Windows refuses a recording per device while a game with anti-cheat runs.
- New in 1.2.2, the device plan from a recording in which the game hardly loaded the processor (the busiest core under 25%: a light game, one limited by the graphics card, or the menu): it used to give no plan and now takes the devices off Core 0 to the quietest cores. Such a recording shows no cores the game needs, so the plan cannot keep away from them; it says so, and a recording during a match may choose other cores. Automated tests only.
- New in 1.2.0, **Gaming Power**: it is the plan in use on my PC, imported by hand before this version. **Add and use…** and its undo have only run in automated tests. It is a recommendation; the PC check marks it not proven.
- New in 1.2.0, **Share your setup**: opened once for real. What it takes out (names, serial numbers, ids, addresses, paths) is checked by automated tests; look at the preview before you post it.
- The same for power and USB: battery values, switching the power plan, a change to a plan that is not the active one, restoring a power plan backup, **Don't wake the PC** and undoing **Keep awake**.
- An Optimizer test has gone across one Windows restart for real (written, restarted, resumed, measured, then stopped). Its double-check round, a test run to its end across restarts, and **Repair…** after a real crash have only run in automated tests.
- The pages were reworked for 1.0.0. The change engine behind them is the one the test builds used. Real changes of mine have now gone through Home, Interrupts, Network, Overlays, USB Map (maker apps), the Optimizer and Recovery; not yet through Power.
- New in 1.1.0, **Overlays**: switching off, switching on again and undoing on Recovery were done for real and read back. **Check this program** against a game has not been done. That a Vulkan extra really stays out of a game once its switch is set follows from the Vulkan loader's documentation; it was not checked in a game. The page knows a short list of programs and files, and the places it names in other apps were not checked against each app's current version.
- New in 1.1.0, **Maker apps that install themselves**: the switch was set and removed for real and read back, but no device that brings such an installer was plugged in, so whether an installer really stays away is not checked. Microsoft does not document the setting, and a maker can still bring its app another way.
- New in 1.1.0, **Several in a row**: no queue of Optimizer tests has been started on a real PC. Nothing is corrected across the tests of a queue, so with many tests the chance that one keeps a result that is really noise grows, as it does for the same number of single tests.
- Power values are the plan's own; a Windows power mode or Group Policy may override them, and that is not shown.

Measurements

- One Before / After pair can be wrong; see [Reading your result](#reading-your-result).
- The recordings on Interrupts, GPU Affinity and Network, and **Driver activity**, need administrator rights, and Windows refuses them while a game with kernel anti-cheat runs (seen with Apex Legends and EA Javelin; others not tried). **Record while gaming** is made for that case; it recorded matches of Apex Legends on my PC while EA Javelin ran.
- **Interrupts** shows the core Windows reports for a device. For older line-based interrupts Windows reports none (**can't be confirmed**). On one PC a user reported, it reported none for two message-signaled devices either, after several restarts (**not confirmed**). In both cases only **Measure** shows where the work really runs.
- Interrupts are counted per driver file (graphics as `dxgkrnl.sys`, many devices as `Wdf01000.sys`), so two graphics cards cannot be told apart.
- A real PresentMon has not been used yet (tested with a stand-in). The built-in frame capture (**Expert options**) sees no dropped frames and misses Vulkan and OpenGL games that do not use DXGI.
- No temperatures, fans, voltages or power draw: they need a kernel driver.

Automatic CPU rules

- Not tried yet: other anti-cheat systems, long-term use with an anti-cheat, standard user accounts, several people signed in at once, laptops, and the buttons on Every start other than **Set up again**, such as **Stop helper**, **Start now** and **Remove…**.
- A rule matches programs by file name only, in every account on the PC.
- If the AgentTweaker folder stops being safe (moved, or its permissions changed), CPU Affinity › Every start says **Unsafe folder** and offers **Switch off helper**; until someone clicks it, Windows keeps starting the helper from there. A program that takes the helper's name first can keep it from starting (**Blocked**).

Hardware and Windows

- Not tried: Intel and hybrid processors, AMD processors with 3D V-Cache on one of two CCDs (7950X3D, 9950X3D; their note on Power and their rule in Home's device plan are untested reasoning), several graphics cards, Wi-Fi, network cards with RSS, external USB hubs, USB4, laptops, Windows 10, Windows on Arm.
- More than 64 logical processors: interrupt cores are shown but cannot be changed, and Home's load map covers one processor group.
- So far AgentTweaker has only run with administrator rights: a window without them, and the Windows prompt that asks for them, are untested. Keyboard-only use and screen readers have not been tried by hand.

General

- It is unsigned (see [Is it safe?](#is-it-safe)) and English only, and at 160 % zoom the detail column of USB Map is cut off.
- It belongs in a folder only administrators can change: from anywhere else, **Restart as administrator** would start files another program could have swapped. **Install…** puts it there, but it cannot tell whether the files it copies are the ones you downloaded: a program without administrator rights could have changed them in the download folder before. That is the same risk as copying the folder by hand; comparing the zip's SHA-256 before you unpack it is the check for it.
- **Install…** and **Update…** are new in 1.1.0. One real update from 1.0.0 was done on my PC. A first installation, a step that fails with its way back, and the path through the Windows prompt in a window without administrator rights have only run in automated tests.
- The update from inside the app is new in 1.3.0. Finding the latest release, downloading it, checking it against GitHub's SHA-256 and unpacking it were run against the real 1.2.4 release, and the installation that follows uses the steps of **Update…**. The whole way, from the click on **Update now** to the new version opening, has not run for real yet, because no later release existed to update to; neither has it in a window without administrator rights. If it fails, the version you have stays installed and the zip works as before.

## Every page in detail

**Home.** **Recommended setup** (new in 1.2.7) lists the steps AgentTweaker recommends: a measurement, the Gaming Power plan, the three steps of **Your cores and games** and, with a network cable connected, network power saving. A ring counts the ones that are done; a step that does not apply to your PC, is only optional on your processor or could not be read is shown and not counted. The list changes nothing; **Open** leads to the step. The **PC check** covers processor idle, the power plan on AMD processors with 3D V-Cache on one of two CCDs, the NVIDIA driver on RTX 50 cards, the graphics card's interrupts, interrupt priority, shared interrupt lines, the network connection, the age of the network driver (new in 1.2.7; it does not look up whether a newer one exists) and network power saving. It also has a **Power plan** row that recommends Gaming Power, marked not proven. Below it: shortcuts to the four most common tasks, **Share your setup** (a picture, a short text and a data file of your PC, with names, serial numbers, ids, addresses and paths taken out; nothing is sent, you save or copy it), and the live load of every core.

**Home › Your cores and games.** Three steps. **Keep the game off Core 0** (optional, offered by the number of cores a game has on your processor) saves a rule that applies at every start of the game. **Record while gaming**: start a match, click it, switch back within 10 seconds; 1 to 2 minutes later it shows how much the game loaded each core and how much device work each core had. **Move the devices…** then puts one plan in front of you: no device that can be moved stays on Core 0 or on a core the game loaded heavily, a device with no core set counts too, and the graphics card, the mouse's USB controller and the network adapter each get a free core to themselves while the others share what is left. On Intel processors with efficiency cores every device goes to a performance core while one is free; on AMD processors with 3D V-Cache on one of two core groups the mouse goes to the V-Cache cores and the rest to the others first. Storage and PCIe root ports are never moved. After the restart, **On the new cores:** says for every device how it is known that it works there (Windows' own report, or **Check with a 10-second trace**), and a second recording gives **Before and after**. **Undo the device plan…** puts everything back in one step.

**System.** **Processor**, **Graphics** (driver and monitors of every card) and **Devices** (each problem with its reason and next step); full tables under **Technical details** (on Devices: **All devices**). **Copy PC summary** puts a short parts list on the clipboard (see [Feedback](#feedback)).

**USB Map.** One card per USB controller with what is plugged into it, each device's port, speed and power settings. **Keep awake** stops Windows from switching the selected device, with all its parts, off to save power; **Don't wake the PC** stops it from waking the PC. **Maker apps that install themselves** says whether Windows runs the setup programs a driver brings along, and blocks or allows them.

**Power.** **Overview**: your plans as cards, what the selected plan does in plain rows, **Use this plan…** and backups; while Gaming Power is not on your PC, **Add and use…** adds it and puts it in use as one change. **All settings**: every setting, hidden ones too, with plain names. **Compare**: two plans side by side.

**Interrupts.** Devices grouped by kind, each with the core that handles it. **Windows decides** or **Pick cores** on the processor map, which suggests free cores; **Advanced options** (open from the start) has the priority and shows the interrupt mode (MSI); changing the mode needs **Expert options**, which a button next to it turns on. **Measure** (administrator rights) shows the drivers that kept the processor busiest and where their work ran. A core you set that Windows does not report says why: **waiting for restart**, **can't be confirmed** or **not confirmed**. **Open the guided steps** leads to Home, which moves all devices at once for your game.

**CPU Affinity.** **Set cores**: pick a running program (or several processes at once: hold the mouse button and move over the rows, or Ctrl+click) and its cores, then **Just this time…** or **Every time it starts…**; **Changed since AgentTweaker started** lists what you set, each with **Undo**. **Every start**: your automatic rules, how the helper is doing and the one button that puts it right; a click on a rule opens it to change its cores, also while the program is not running. When a game refuses a hard affinity, the same cores are set as CPU sets, a preference Windows may override under load.

**GPU Affinity.** Where your graphics card's interrupts run now, and numbered core suggestions. **Test these cores** lets the Optimizer try them; **Check now (5 s)** (administrator rights) says whether the interrupts really run where they are set; **Use #1 without testing…** sets one directly.

**Network.** **Check my connection** (**Quick** 30 seconds, **Normal** 1 minute, **Thorough** 2 minutes) shows where lag starts, lag spikes, lost answers and a timeline of every ping; with administrator rights also which core handles the network card. **Driver settings**: the card's settings grouped by what they do, with a plain editor.

**Overlays.** **Extras in Vulkan games**: what is registered on this PC, what each one is, and **Turn off…** for overlays, capture and shader recording. **Windows game recording**: one switch for the whole PC. The overlay programs that are running, each with the place of its own switch. **Check a running game**: pick a program, click **Check this program**, and it names the overlay files loaded in it. The page never calls an overlay a fault; whether one costs anything is for Benchmark to measure.

**Benchmark.** **Measure Before**, change one thing, **Measure After**, with **Smoothness test (graphics)**, **Reaction time (Windows timer)**, **Driver activity** (administrator rights) or **Network ping to your router**, each **Quick**, **Standard** or **Thorough**. The verdict comes with a chart, the statistics and a check that both ran the same way. **Save report…** writes HTML, Markdown, CSV or raw data. PresentMon CSV files: **More ways to measure (advanced)**.

**Optimizer.** Pick what to improve (**Graphics card or other device**, **Power setting** or, for a wired card, **Network card setting**), then **Review and start…**. **Several in a row**: tick several, click **Review and start queue…**, and they run one after another; device tests can be ticked only when they need no Windows restart (**Expert options** with devices restarted in place). A restart card says when to restart and, once Windows has restarted, to click **Resume**; the measurement uses a built-in test program, not your game, so leave out cores your game needs. Before a test that restarts devices in place, it asks you to close an open game. The result: one bar per option, and **Better setting found and kept** or **Nothing kept**; under **Numbers**, **Show** lists every other value the test measured, marked as not double-checked. **Abort and restore…** puts everything back.

**Recovery.** How close you are to your original settings, and every change by day with its status (**Active**, **Waiting for restart**, **Undone** …). After a restart, AgentTweaker checks the changes that waited for it as soon as it starts with administrator rights. **Undo this change…** puts back one change, **Undo all changes…** every original value; a change that needs attention gets its own button, such as **Repair…**.

## How this was built

- AgentTweaker is my design: what it shows, what it may change, and the rule that every change needs your OK and has a way back. The decisions are mine, and every real test ran on my own PC.
- The code that changes Windows or runs with administrator rights is the part that got the most review. How a change is saved, checked and undone is under [Is it safe?](#is-it-safe).
- It is closed-source, by choice. The public repository holds the download, this README, the license and the release notes. What you can check yourself is in [Is it safe?](#is-it-safe) and in the list of [what it changes](#what-agenttweaker-changes-on-your-pc).
- The PC check says how well each finding is backed, and marks advice without evidence behind it as not proven instead of repeating it.

## Feedback

So far AgentTweaker has been tested on one PC: mine. A report from yours is the fastest way to find what I could not see here. Send me:

- what **Share my setup** on Home makes (new in 1.2.0): a picture, a short text and a data file, with your names, serial numbers, ids, addresses and paths taken out; or the text of **Copy PC summary** (System page): processor, graphics cards, monitors, Windows and device health, without your PC name, your user name or any device id;
- the page, what it said and what you did (a screenshot helps);
- what you changed, and what **Recovery** says about it now (for a program's cores: what CPU Affinity says);
- whether a game with anti-cheat was running.

Before you post a screenshot, keep these closed: **Technical details**, a graphics card's **Details** and **All devices** (System), and **Network adapter** (Network). They show device ids, the MAC address and, on Recovery, your Windows user name and PC name. Also leave out the device details on USB Map, and the program list and the rules on CPU Affinity.

A report from **Save report…** names your PC: delete that line first. An Optimizer report also lists device ids under "Settings involved": delete them too, or post a screenshot of the result card instead.

Where: an issue here on GitHub (**PC report** or **Problem report**), or the [InputLab Discord](https://discord.gg/3kEktvD4zm). I read both.

## Support

AgentTweaker is free, and it stays free. If it helped you, a voluntary donation helps me keep going and test on more hardware:

**[paypal.me/AKrstic43](https://paypal.me/AKrstic43)**

- Nothing is unlocked by donating. Every feature is free for everyone.
- On GitHub, the **Sponsor** button at the top of this repository leads to the same link.

A bug report or a result from a PC I do not own helps just as much.

## License

Free to use. Binary-only release, see `LICENSE.txt` in the download. Not open source. The .NET runtime and the libraries bundled with the app keep their own licenses: `THIRD-PARTY-NOTICES.txt` and `THIRD-PARTY-NOTICES-DOTNET-RUNTIME.txt` in the download.

Windows, NVIDIA, GeForce, AMD, Ryzen, Intel, Killer, Apex Legends, EA and other product names are trademarks of their respective owners. AgentTweaker is an independent tool, not affiliated with or endorsed by any of them.
