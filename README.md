# Unplug E-paper Station

A Raspberry Pi appliance that brings music, radio, podcasts, weather and local transport to a single e-paper display tucked into a photo frame, all controlled by eight physical keys.

This project is part of [Unplug Neo](https://unplug-neo.com), an upcoming platform about digital minimalism and my philosophy on technology and the human experience.

![E-paper Home Station showing the home menu, with the eight-key keypad beside the display](assets/station-on-bookshelf.jpeg)

![E-paper Home Station showing the home menu, with the eight-key keypad beside the display](assets/weather.jpg)

![E-paper Home Station showing the home menu, with the eight-key keypad beside the display](assets/station.jpg)

## What it does

- Browse and play a local lossless album collection by album artist, year and album name.
- Stream internet radios.
- Listen to podcasts added either manually or automatically via RSS feeds.
- Check the weather for several locations.
- Check live bus and tram departures at stops near my place in Brussels and see where the vehicles are on the public transport network.
- Play through an SMSL AD18 amplifier or switch to a configured Google Cast speaker that sits in the kitchen.

## Under the hood

A Raspberry Pi 4 runs a Python application under systemd. The app reads the keypad, renders the Waveshare e-paper display, and routes audio to mpv or Google Cast. A separate import command checks incoming albums for metadata conflicts and duplicates before moving them into the library and rebuilding the catalogue. Podcast episodes can be added individually with a single command or collected automatically via RSS.

An interactive command-line editor lets me add, edit, remove and reorder radio stations.

- [Architecture](docs/ARCHITECTURE.md): hardware, software and data flows
- [Interface walkthrough](docs/INTERFACE.md): the eight keys, real screens, and how to browse and control playback

This repository is a technical showcase. The application source and live deployment configuration are not published here. A fresh-device install and reusable configuration are still planned.
