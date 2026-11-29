A single file, plex_fake_tv.py, and everything is configured from setup pages in your browser. I tested it against a fake Plex server with generated clips. The Plex sign-in and the install command haven't been run, and the install command is the one I'd watch on your first try.

To install on Ubuntu:

sudo python3 plex_fake_tv.py --install

This installs ffmpeg if it's missing, copies the app to /opt/plex-fake-tv, and starts it as a service that comes back after reboots. It then prints the setup address, http://<your-ip>:5004/setup. --uninstall removes the service and keeps your settings and ads.

Setup pages (only reachable from your home network):

Settings: a "Sign in with Plex" button, so you don't have to hunt for a token. You can also tick which libraries to include, set the ad break length and the number of streams, and map file paths if Plex is in Docker.
Channels: rename, renumber or switch off the auto-made channels (Kids, Movies, one per genre).
Ads: upload or delete ad clips for each channel from the browser. Kids uses its own folder and Movies uses its own. Any channel without ads falls back to General.
Status: what's on air now, a rescan button, and the exact addresses to paste into Plex's Live TV setup.
