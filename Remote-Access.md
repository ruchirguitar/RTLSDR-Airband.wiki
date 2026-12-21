# Using the GUI from other devices

> These features are on the `dev/transcription` and `dev/search-housekeeping` branches ([PR #2](https://github.com/ruchirguitar/RTLSDR-Airband/pull/2), [PR #3](https://github.com/ruchirguitar/RTLSDR-Airband/pull/3)) until they are merged.

By default the GUI only listens on this computer, and nothing on it needs a password. To open it from a phone or laptop on your network:

1. On the computer running it, set a password in **Process Control → Access from other devices**.
2. Start it with `python3 app.py --lan`.
3. On the other device, open `http://<that computer's address>:5050` and log in.

Without a password, other devices are refused even with `--lan`. Changing the password logs every device out. The connection is plain HTTP, so use this only on a network you trust.

Regardless of `--lan`, the GUI refuses state-changing requests sent from other websites (a foreign `Origin`), and requests addressed to a non-localhost name from this computer. Together these block cross-site request forgery and DNS-rebinding attacks from a web page open in your browser.
