# Shlink Web Client on TOS

Shlink Web Client provides a browser interface for creating and managing short URLs on an existing Shlink server.

Open the app from TOS or visit `http://NAS-address:19400/`. Use the browser interface to add your Shlink server URL and API key. Your browser must be able to reach that URL. Use a dedicated API key and connect over HTTPS when sending requests beyond your trusted network.

The TOS package serves the official v4.9.1 web client on x86-64 and ARM64 using one container. It has no preconfigured Shlink servers. The browser connects directly to each server you add.

[Upstream documentation](https://github.com/shlinkio/shlink-web-client/tree/v4.9.1) · [Privacy policy](PRIVACY.md)
