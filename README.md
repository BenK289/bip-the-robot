<p align="center">
  <img src="images/bip-anime.svg" alt="Bip, the little robot, waving" width="270">
</p>

<h1 align="center">Bip The Robot</h1>

<p align="center">
  Bip is a small robot that floats on your desktop and gently reminds you<br>
  to sit up, drink water, take a break and be on time for your appointments.
</p>

<p align="center">
  <a href="https://github.com/BenK289/bip-the-robot/releases/latest"><b>Download the latest version for Windows</b></a>
</p>

<p align="center">
  <img src="images/readme-reminders.png" alt="Bip and his reminders: posture, water, break, appointment, well done, asleep" width="860">
</p>

This page hosts Bip's installers and release notes. The source code is not public.

## What Bip does

- **Posture and eyes** every 30 minutes, **water** every 60 minutes, **a break** every 50 minutes. Each interval can be set from 5 to 240 minutes in Settings, or by voice ("remind me to drink water every hour").
- **He shows you the move**: during a reminder, Bip rolls his shoulders, tilts his head, sits up straight, looks far away, drinks a glass or stretches.
- **Appointments**: typed in by hand or read from a calendar link (ICS), announced a few minutes ahead and again on time. The past month stays visible.
- **Look far away, 20 seconds**: Bip counts down on his belly, then cheers.
- **He knows when to stay quiet**: he sleeps while you are away, outside your working hours, in full screen or in "Do not disturb".
- **Statistics**: a star chart (water, break, posture) and a short recap of your week, month or year, with never a reproach.
- **A round menu**: click Bip and paper buttons pop out of his antenna in a half circle: open Bip, quiet time (do not disturb, focus for 25 or 50 minutes, hidden mode), I drank a glass, I'm taking a break, talk, timer (5, 10, 25 min, 1 h, your recent named timers, stop), screenshot and sound on / off. The arc turns toward the free side of the screen, and Bip looks at the button under your mouse. Right-click for the full menu.
- **One window** for everything else: home, appointments, tools, statistics, settings (Bip's size, volume, hours, language).
- **New versions**: when a newer release is out, Bip tells you in a bubble, with a button that downloads the installer. He never installs anything by himself.
- **Hidden mode**: Bip slips halfway behind the edge of the screen.
- **Hidden, but not silent**: when you hide Bip from his tray icon, his bubbles arrive as Windows notifications, under his name, with the same buttons ("Done", "Later", "Got it"). A reminder leaves when its time is over; a ringing timer or an appointment stays on screen until you answer. If Windows would not show it (notifications turned off, full screen, a presentation), Bip shows up himself for a timer or an appointment. One switch in Settings turns this off.
- **Voice commands, in English**: hold a key (Ctrl + Alt + B by default) or click Bip and choose the microphone, then say a short sentence: "timer 10 minutes for pasta", "pause the timer", "I drank a glass", "do not disturb until 3 pm", "focus for 25 minutes", "dentist tomorrow at 3 pm" (always confirmed before it is added), "take a screenshot", "set volume to 50 percent", "move to the top left"… Bip answers with bubbles and little sounds; he does not talk.
- **Tools page**: several timers at once, with an optional name (also in Bip's menu), each with +5 min, pause and stop; a focus session (do not disturb, and Bip rings at the end); a screenshot button that opens the Windows Snipping Tool; and shortcuts to the Windows settings that help your eyes and focus (night light, brightness, focus session, notifications). Bip opens these pages but never changes a Windows setting himself.

Everything stays on your computer, including the summary of your days, which you can erase with one button. There is no account and no data sent anywhere. The voice is turned into text on your computer, by a small speech recognition model (Whisper); the microphone only opens while you hold the key. The only network access is reading the calendar link, if you give one, downloading the speech model (32 MB) once, when you turn the voice on, and asking GitHub once a day whether a newer version of Bip has been released (you can turn this off in Settings).

The app speaks French and English.

## Install (Windows 10 / 11, 64-bit)

1. Download the latest installer (`Bip_x.y.z_x64-setup.exe`) from the [Releases page](https://github.com/BenK289/bip-the-robot/releases) and run it. It needs no administrator rights: Bip goes into your own user folder (`%LOCALAPPDATA%\Bip`).
2. The installer is not signed yet, so Windows SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.
3. Bip needs WebView2, which is part of Windows 11 and of most Windows 10 PCs. If it is missing, the installer downloads it from Microsoft.
4. On first launch, a short welcome tour opens, and Bip starts with Windows from then on. You can turn that off in Settings (or in the Task Manager, "Startup apps").

Each release lists the SHA-256 of its installer, so you can check your download.

The voice commands are off until you turn them on; Bip then downloads the speech model (32 MB) once. They need a processor with AVX2 (most PCs since 2015; not some Celeron and Pentium Silver).

To uninstall: Windows Settings, Apps, Bip. This also removes the start with Windows. Your settings and the summary of your days stay in `%APPDATA%\app.bip.assistant` unless you tick "Delete the application data" in the uninstaller.

## Updates

Once a day, Bip asks this page whether a newer release is out. If so, a bubble offers to download the installer; nothing is installed by itself, and you can turn this off in Settings. Run the new installer over your current Bip: your settings and history are kept.

macOS: coming soon.
