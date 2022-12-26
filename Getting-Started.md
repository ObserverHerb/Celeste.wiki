# F.A.Q.

## What *Is* Celeste?

Celeste is a Twitch bot. She started as a passion project and eventually became the official bot of the [Observation Deck](https://www.twitch.tv/observerherb). The main design goal of Celeste is to respond to commands and events with audio and video, while maintaining low CPU use and a small memory footprint.

## What Is Celeste *Not?*

**Celeste is not a "chat" bot.** She does not have her own Twitch account and does not generate responses in chat.

**Celeste is not a "web app."** Celeste does not run in a browser source in OBS, for example. She is a desktop application that must be captured in your broadcast software the way you would capture a game running on your desktop.

**Celeste is not a general purpose bot.** Celeste is designed to do a few things very well, rather than many things acceptably well.

## Can I Use Celeste?

You can! Celeste's code is, and always will be, free. An installer for Windows and major Linux distributions is in the works (and possibly for macOS as well some day). Be aware, though, that while Celeste is _available_ to the general public, that is not her primary purpose. Non-technical streamers may find Celeste difficult to set up and use. Before taking Celeste for a spin, _make sure she's the right bot for you!_

# Features

* **Chat widget** - Celeste is primarily a chat window with configurable fonts and colors which can be captured by OBS Studio.
* **Background music** ("Vibe Player") - Celeste can be configured with a music playlist that can be played via the `!vibe` command. The volume can be controlled via the `!volume` command. Volume can be ramped up or down on a curve over time. Volume can also duck under volume of videos so the audio doesn't conflict.
* **Arrival announcements** - When Celeste sees a person chat for the first time, she will welcome them with a configurable audio message and their profile picture.
* **Extensible audio and video commands** - Celeste can be configured to respond to chat commands with an audio or video file. It can be a single file or a directory of files from which a random one will be chosen. Commands can be protected so that only moderators can run them.
* **Pulsar** (OBS plugin) - Pulsar allows Celeste to talk to OBS Studio and can be configured to change scenes and source positions on command.
* **Channel protection** - When enabled, Celeste will ask the user, upon exiting the application, if they wish to enable emote-only mode in the channel.
* **Portrait video** - A video can be selected to play whenever Twitch "pings" the bot.

# Installation and Configuration

You will need the following to run Celeste.

* A developer account with Twitch. (Any Twitch user can create one here: https://dev.twitch.tv)
* An SSL certificate. (Twitch does not acknowledge self-signed certificates. One can be obtained for free from https://letsencrypt.org).
* A web server on your local network that can receive requests from Twitch over port 443 and redirect them to the machine running Celeste (default port 4443). This is for authentication and receiving events such as cheers and subscriptions. (Common server software is Apache and Microsoft IIS. Celeste has been tested with lighttpd.)

## Windows

