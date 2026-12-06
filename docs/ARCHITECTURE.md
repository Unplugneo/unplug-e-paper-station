# Architecture

[Back to the showcase](../README.md) · [Interface walkthrough](INTERFACE.md)

The Unplug E-paper Station runs on a Raspberry Pi 4. Eight physical keys control a Python application that renders the interface on a Waveshare e-paper display and routes playback to a USB amplifier or a Google Cast speaker.

| Component | Role |
|---|---|
| Hardware | Raspberry Pi 4, Waveshare 7.5-inch V2 e-paper display, SayoDevice USB keypad and SMSL AD18 USB amplifier. |
| Application | Python handles keypad input, navigation, display rendering, playback state and background refreshes. systemd starts and supervises the application. |
| Playback | mpv handles local playback through the SMSL amplifier. A separate Google Cast backend plays through a configured speaker on the local network. |
| Media sources | Music comes from local FLAC and MP3 files. Internet radio uses configured stream URLs. Podcast episodes are added individually by link or collected from RSS feeds. |
| Information sources | Open-Meteo provides weather forecasts. The STIB/MIVB (= Brussel's Public Transport Company) integration displays live Brussels bus and tram information for configured stops and routes. |
| Local state | A generated catalogue indexes the music library, SQLite stores the podcast inbox and listening progress, and a local cache holds weather data. |
| Administration | Separate commands handle music imports and podcast management. Music imports validate metadata and check for duplicates before updating the library and catalogue. An interactive editor manages the ordered radio station list, validates URL format and backs up the previous list on save. The application loads the saved list on restart. |

## How the parts fit together

A key press changes the current screen or sends a playback command. The application redraws the relevant screen and tracks what is playing. Weather and transit data refresh in the background, independently of keypad navigation.

Media management is separate from the on-device interface. The keypad is for browsing and listening; imports, subscriptions and configuration are handled separately.
