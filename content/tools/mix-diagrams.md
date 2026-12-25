---
title: "MUS 109 Mix Diagrams"
weight: 3
summary: "A REAPER script for marking what you hear and exporting seven kinds of figure."
---

Mix Diagrams is a REAPER script. You listen to a finished recording and mark what
you hear: the sections of the song, the sources, and where each source sits. The
tool draws the diagrams.

It records what *you* hear. It doesn't read the pan, EQ or level settings in
REAPER, and it doesn't analyze the audio for you. The one exception is optional:
it can show the measured loudness beside the contour you drew.

Your analysis is saved inside your REAPER project, the same `.rpp` file you
submit with the [final paper](/assignments/final-paper/).

- [Install it](/tools/mix-diagrams-install/). We do this together on January 27.
- [Read the workflow](/tools/mix-diagrams-workflow/), from a song to figures in Word or Google Docs.
- [Do the diagram labs](/lectures/week-5/diagram-labs/), starting February 10.
- Try the demo: [Fire demo.rpp](https://github.com/tatecarson/reaper-mix-diagrams/blob/main/demo/Fire%20demo.rpp), a sample analysis of Waxahatchee's "Fire". It has no audio, and its values are only examples.

## The panel

The panel has five tabs: Sections, Sources, Space, Frequency and Loudness. You
work from left to right.

![The Space tab, with the figure preview beside the controls](/images/mix-diagrams/panel-space.png)

Three things save time:

- **Preview.** Your figure updates beside the controls as you work.
- **Carry.** A button such as **Carry Verse 1 into Verse 2** copies whatever is still playing into the next section, so you change only what is different.
- **Open report.** This opens a web page of all your figures, each with a **Download PNG** button.

## The seven figures

All of these come from the "Fire" demo.

### Form chart

Which sources play in each section. Use it to see how an arrangement builds.

![Form chart](/images/mix-diagrams/form-chart.png)

### Frequency spectrum

Each source's frequency range, with one figure per section. Use it to find where
sources crowd each other.

![Frequency spectrum for Verse 3](/images/mix-diagrams/frequency-spectrum.png)

### Frequency over time

When each source plays and where its range sits.

![Frequency over time for Verse 1](/images/mix-diagrams/frequency-over-time.png)

### Stereo location

Where each source sits from left to right as the song goes on.

![Stereo location for the whole song](/images/mix-diagrams/stereo-location.png)

### Holistic environment

The sound stage for one section: left to right, and near to far.

![Holistic environment for Verse 3](/images/mix-diagrams/holistic-environment.png)

### Loudness balance

How loud each source seems next to the others, from *pp* to *ff*.

![Loudness balance for the whole song](/images/mix-diagrams/loudness-balance.png)

### Dynamic contour

How loud the whole track feels as it goes on, with its reference dynamic level.

![Dynamic contour for the whole song](/images/mix-diagrams/dynamic-contour.png)

## Files

Each figure is saved twice in a `Diagrams` folder next to your project: an `.svg`
for Word, and a `.drawio` file you can edit. If you edit a file and export again,
the tool keeps your version and marks it "edited".

The code is on [GitHub](https://github.com/tatecarson/reaper-mix-diagrams).
When I announce an update, choose **Extensions > ReaPack > Synchronize packages**
in REAPER.
