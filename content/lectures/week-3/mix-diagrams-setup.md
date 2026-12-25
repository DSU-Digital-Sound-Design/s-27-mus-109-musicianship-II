---
title: "Mix Diagrams setup day"
weight: 2
---

Today everyone gets [MUS 109 Mix Diagrams](/tools/mix-diagrams/) running in
REAPER. You won't need a diagram until February 10. That gives us two weeks to
fix anything that goes wrong.

## Before class

- Install REAPER 7 or newer from [reaper.fm](https://www.reaper.fm/download.php). If you have an older version, install over it.
- Bring your laptop, its charger and one uncompressed song file.

## In class

Follow the [install guide](/tools/mix-diagrams-install/). We go one step at a
time and wait for each other.

1. Find your computer in the guide's first table. For almost every Windows laptop the file is `reaper_reapack-x64.dll`.
2. Install ReaPack, then restart REAPER.
3. Use ReaPack to install ReaImGui, then restart REAPER again.
4. Use ReaPack to import the course repository and install MUS 109 Mix Diagrams.
5. Run **Script: MUS109_Check_Setup.lua** from the action list. You want it to say **PASS**.
6. Run **Script: MUS109_Mix_Diagrams.lua**. The panel opens.

## If it says FAIL

Each FAIL line has a **Fix**. Try it, then run the check again. If you are still
stuck, send me the whole report. On Windows, right-click inside the **ReaScript
console output** window, choose **Select All**, then press **Ctrl+C**.

Two problems come up often on Windows:

- Your browser renamed the download, as in `reaper_reapack-x64 (1).dll`. Rename it back.
- The file is in a folder inside **UserPlugins**. Move it directly into **UserPlugins**.

## If you finish early

Open the [Fire demo](https://github.com/tatecarson/reaper-mix-diagrams/blob/main/demo/Fire%20demo.rpp)
in REAPER, using the download button on that page. Click through the five tabs
and watch the previews. Then start a project for the song you brought:

1. Make a new folder for the recording.
2. Drag your file into a new REAPER project so it starts at 0:00.
3. Save the project into that folder.

Everyone's Check Setup must say PASS by Wednesday, February 10.
