# pihole-privacy

Personal Pi-hole gravity blocklists for blocking telemetry, metrics, and ad-delivery domains across home devices.

## Lists
- `firetv.txt` — Amazon Fire TV telemetry, metrics, and ad-delivery endpoints (does not block Prime Video, Netflix, Hulu, Disney+, YouTube, YouTube TV, or Appstore).
- `tcl-googletv.txt` — TCL Google TV telemetry, ACR, logging, and ad-delivery endpoints (preserves TCL OTA firmware updates, Google TV OS/Play updates, AirPlay, Chromecast, and Ambient Mode).

## Usage in Pi-hole
1. Add the raw URL to **Pi-hole → Adlists**.
2. Run:
   ```bash
   pihole -g
   ```
