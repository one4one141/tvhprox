# tvhprox

**Plex Fake TV** – Turn your Plex libraries into live TV channels.

A single-file Python app that emulates an HDHomeRun-compatible tuner. Plex discovers it automatically and treats your media as live channels complete with ad breaks.

Everything is configured through a simple browser UI — no manual tokens or config files required.

---

## Features

- **One-file install** – just `plex_fake_tv.py`
- Automatic channel generation from your Plex libraries
- Browser-based setup (Settings · Channels · Ads · Status)
- “Sign in with Plex” button (no token hunting)
- Per-channel ad support (Kids / Movies / General)
- Configurable ad-break length and concurrent streams
- Path mapping for Docker / remote Plex installations
- Runs as a systemd service (survives reboots)
- Status page shows what’s currently airing + exact URLs for Plex

---

## Requirements

- Ubuntu / Debian
- Python 3
- FFmpeg (installed automatically by the installer)
- A running Plex Media Server

---

## Installation

```bash
# Download the script
wget https://raw.githubusercontent.com/one4one141/tvhprox/master/plex_fake_tv.py

# Install as a system service
sudo python3 plex_fake_tv.py --install
```

The installer will:

1. Install FFmpeg if it is missing  
2. Copy the app to `/opt/plex-fake-tv`  
3. Create and enable a systemd service  
4. Print the setup URL (usually `http://<your-ip>:5004/setup`)

### Uninstall

```bash
sudo python3 plex_fake_tv.py --uninstall
```

Your settings and uploaded ads are kept.

---

## Setup

Open the setup page from any device on your home network:

```
http://<your-server-ip>:5004/setup
```

### 1. Settings
- Click **Sign in with Plex**
- Select which libraries to include
- Set ad-break length and maximum concurrent streams
- Map file paths if Plex is running in Docker

### 2. Channels
- Rename, renumber or disable the auto-generated channels  
  - Kids  
  - Movies  
  - One channel per genre

### 3. Ads
- Upload or delete ad clips for each channel type
- Kids and Movies have their own folders
- Channels without specific ads fall back to the **General** folder

### 4. Status
- See what is currently playing
- Rescan libraries with one click
- Copy the exact addresses needed for Plex Live TV setup

---

## Adding to Plex

1. Go to **Settings → Live TV & DVR**
2. Click **Set Up Plex Tuner**
3. Enter the IP and port shown on the Status page  
   (example: `192.168.1.50:5004`)
4. Follow the on-screen steps

---

## How Plex Live TV Integration Works

Plex Live TV & DVR expects a tuner device (normally an HDHomeRun box) that can be discovered on the network and can stream live channels.

**tvhprox** emulates that device using the same simple HTTP protocol. Here’s the flow:

| Step | What happens |
|------|--------------|
| **Discovery** | Plex finds the device via `/discover.json` and `/device.xml`. These return the fake device name, number of tuners, and base URL. |
| **Lineup** | Plex requests `/lineup.json`. The app replies with the channels it generated (Kids, Movies, genre channels, etc.). |
| **Tuning** | When a user selects a channel, Plex requests a stream URL. The app plays the next item from that channel’s library and inserts ads if configured. |
| **Guide** | The Status page provides the addresses to paste into Plex so it knows where to pull channel and programme information. |

### Why this works so well

- Plex already knows how to talk to HDHomeRun devices → no special plugins needed.
- You get a full Live TV experience (channel surfing, DVR recording, guide) using **your own media**.
- The web setup pages let you control which libraries become channels, rename them, and manage ads without editing config files.

### Practical result

Once you add `http://your-server-ip:5004` as a tuner in **Plex → Settings → Live TV & DVR**, the channels appear just like real broadcast channels. Users can flip through them, set recordings, and watch “live” content generated from your Plex libraries.

---

## Notes

- Setup pages are only reachable from your local network
- Default listen port is **5004**
- Tested against a fake Plex server with generated clips — real-world testing recommended

---

## License

MIT
