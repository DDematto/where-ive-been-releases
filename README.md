# Where I've Been

**A map of your travels, made from your own photos.** Add photos from a phone or camera and each
one lands on the map where it was taken. The countries and US states you've been to light up,
and a timeline lets you look back at one year, a few years, or a single month.

> **In development (version 0.1).** Expect rough edges and changes between versions. This
> repository only hosts the Windows installer and its updates; the source code is private.

![The map with a sample trip: visited countries and US states shaded, photo pins, the travels panel and the timeline](map.png)

## Download

Get `WhereIveBeen_<version>_x64-setup.exe` from the
[latest release](https://github.com/DDematto/where-ive-been-releases/releases/latest) and run it.

- It installs for your Windows user only, so it doesn't ask for admin rights.
- It needs nothing else: Windows 10 and 11 already include the WebView2 engine it runs on.
- The installer isn't signed with a paid code-signing certificate yet, so Windows SmartScreen may
  say *"Windows protected your PC"* the first time. Click **More info → Run anyway**.

## Updates

The app checks this repository for a new version when it opens and every few hours, and shows
**"Version X is ready · Update"**. Clicking Update installs it and restarts the app; your photos
and places are untouched. Every update is cryptographically signed, and the app refuses any
update that isn't.

## Your photos stay yours

- Photos are linked where they already are on your computer, not copied or uploaded. The app
  keeps only a small display copy of each, with the location and camera details stripped out.
- What goes over the internet: map tiles from [OpenFreeMap](https://openfreemap.org) for the
  area you're looking at; place names from [Photon](https://photon.komoot.io) only if you turn
  on **Look up town and street names**; and the update check here, which sends nothing personal.

## Questions and problems

Open an [issue](https://github.com/DDematto/where-ive-been-releases/issues) with what happened
and the version shown in the app.
