# MyVPN

Dark Tunnel-like VPN app for Android (phase 1+2).

- 4 screens: Home, Servers, Add Config, Settings (dark black + neon green)
- Supports SSH, Trojan, VMess, VLESS config import (paste link, clipboard, file; SSH manual fields)
- Server list saved on phone, ping test, select/copy/delete
- Bangla / English language, auto-update check via GitHub Releases
- Target APK size under 15 MB (minified release, arm64-v8a only, minimal libraries)
- Tunnel engine (Xray core) is phase 3 — Connect button honestly says engine is coming next, it does not fake a connection.

Build: GitHub Actions workflow `.github/workflows/main.yml` unzips `project.zip`, builds signed minified release APK, publishes Release `v<run_number>`.
