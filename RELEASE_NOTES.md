# AgentTweaker v1.0.0 — power, interrupts, CPU cores and network in one app

**The first public AgentTweaker release. AgentTweaker is a free Windows tool that shows how your PC is built and helps
you tune it. A PC check says how well each finding is backed. You see and confirm every change to power, USB,
interrupts, CPU cores and the network before it is made. Benchmark measures your PC before and after a change. The
Optimizer keeps a setting only when it has measured it clearly better twice. Every change can be undone.**

## What's in it

- **Home** — your PC at a glance: the **PC check** (power plan, graphics driver, interrupts, network power saving and
  more; every finding marked measured, documented or not proven), the live load of every core, and **Record while
  gaming**, which shows the cores your game really uses and the devices that work on them.
- **System** and **USB Map** — the processor, every graphics card and whether every device works; every USB
  controller with what is plugged into it and how fast, and **Keep awake** for a device Windows should not switch off.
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
- **Benchmark** — **Measure Before**, change one thing, **Measure After**: a verdict in plain words with a chart and the
  statistics behind it, and PresentMon CSV import for your game's frame times.
- **Optimizer** — tries a few options one by one, measures each, and keeps one only when it is clearly better twice;
  otherwise everything goes back.
- **Recovery** — every power, USB, interrupt and network change, with the old values: undo one change or all of them.
  Changes to a program's cores are undone on CPU Affinity.

## Honest by design

AgentTweaker has no list of tweaks and promises no extra FPS. It offers only what it found on your PC, changes nothing
before you have seen the change and said yes, and calls a change done only when the value read back from Windows
matches. A single Before / After says **Looks better** or **Looks worse**, never more; only the Optimizer, which
measures twice, calls a setting better. The PC check says for every finding whether it is measured, documented or not
proven. On my PC no Optimizer test that ran to the end found an option that was clearly better, and that is a result
it is built to report.

## Tested hardware and limits

One PC: AMD Ryzen 7 9800X3D, NVIDIA GeForce RTX 5070, Killer E3100G 2.5 GbE, four AMD USB controllers, Windows 11 Pro
25H2, always with administrator rights, with the test builds before 1.0.0.

- Done there for real: plugged-in values of the active power plan changed and put back, **Keep awake** for 13 USB
  device entries, the interrupt core of 8 devices, in-place restarts of the graphics card and the network card. The
  CPU Affinity helper started by itself after each of 4 Windows starts, as the Windows system account, and set its
  cores on Apex Legends while EA Javelin ran. An earlier test version, which ran as the signed-in account, did so
  after each of 11 starts.
- Not yet done on a real PC: a network card's driver settings, MSI mode, interrupt priority, battery values,
  switching the power plan, a change to a plan that is not active, undoing **Keep awake**, an Optimizer test across
  Windows restarts, a window without administrator rights. No real change has gone through the pages as reworked for
  1.0.0.
- Not tried: Intel and hybrid processors, two-CCD X3D processors, several graphics cards, Wi-Fi, laptops, Windows 10.

The full list is in the README on GitHub (**Tested hardware**, **Known limitations**, **Is it safe?**).

## System requirements

- Windows 11 or Windows 10, 64-bit (x64); tested on Windows 11 only. Self-contained: the .NET 10 runtime is
  included — copy (do not move) the whole `AgentTweaker` folder into `C:\Program Files` and run `AgentTweaker.exe`.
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
- From a test build (0.1.0 or 0.2.0): stop its helper first and replace the folder as `README.txt` describes; your
  rules and your undo information are kept.

## Verify the download

- The zip's **SHA-256** is on the release page. Check it in PowerShell:
  `Get-FileHash .\AgentTweaker-v1.0.0-win-x64.zip -Algorithm SHA256`
- `BUILD-INFO.txt` names the version, the build time, the source fingerprint, the .NET SDK, the bundled .NET
  runtime and the obfuscation tool, and whether the unit tests passed.
