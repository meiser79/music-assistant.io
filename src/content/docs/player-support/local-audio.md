---
title: "Local Audio"
description: The Local Audio app plays to the soundcard, USB DAC or built-in audio output of the machine it runs on
---

# Local Audio <img src="/assets/icons/loudness-analysis-icon.svg" alt="Preview image" style="width: 70px; float: right;"  loading="lazy" />

The **Local Audio** app plays to soundcards, USB DACs and built-in audio outputs of the machine it runs on. It runs alongside Music Assistant rather than inside it.

The app appears in Music Assistant as a [Sendspin](/player-support/sendspin/) player, found over mDNS on its own. There is no provider to add in Music Assistant. If the player needs pairing before it plays, pair it as described under [Setting Up a Device](/player-support/sendspin/#setting-up-a-device). The pairing code is in the app's log.

### Playing its audio input

The app can also bring the audio input of the machine, such as a line-in, into Music Assistant as a [Sendspin audio input](/player-support/sendspin/#audio-inputs), to play on any player, stereo pair or group. On Home Assistant, two options in the app's configuration go with it:

- **Signal threshold.** The level in dBFS, from -90 to -1, above which the input counts as playing. With it set, Music Assistant can start the input on its own when a signal appears and stop it once the signal is gone, see [Playing Automatically When a Line-In Becomes Active](/player-support/sendspin/#playing-automatically-when-a-line-in-becomes-active). Left empty, the input only plays when you start it. The input stays open while this is set
- **Describe the input with.** A Home Assistant `media_player` entity, such as the Bluetooth or cast receiver feeding the input. The app passes on its title, artist, album, artwork and position, which Music Assistant shows while the input plays

Under Docker Compose, the threshold is the `SENDSPIN_SIGNAL_THRESHOLD` environment variable.

> [!NOTE]
> The app is experimental. It works, but it has not been through wide testing on real hardware.

## Installation

- **On Home Assistant**, install **Local Audio** from the Music Assistant app repository, the same one Music Assistant itself comes from. Choose the output it plays through in the app's own **Audio** panel; nothing in its configuration picks an output.
- **On any other Linux machine**, run the container with Docker Compose, using the `docker-compose.yml` attached to the <a href="https://github.com/music-assistant/local-audio-addon/releases/latest" target="_blank" rel="noopener noreferrer">latest release</a>. Both it and the app are built from <a href="https://github.com/music-assistant/local-audio-addon" target="_blank" rel="noopener noreferrer">music-assistant/local-audio-addon</a>, whose README covers pairing, the environment variables and how to name an ALSA output.

## The Retired Local Audio Out Provider

The app replaces the **Local Audio Out** player provider that used to be built into Music Assistant. That provider can no longer be added. Where one is already configured it fails to load, and its documentation link leads here. The only thing left to do with it is press **Remove** in its settings.
