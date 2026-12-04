# Gambler Better (Fabric, Minecraft 26.3)

Client-side /pay tracker: sessions, loss limit, confirm prompt, per-player ledger, HUD, CSV export.

## Get the jar from GitHub (no setup on your PC)
1. Push this folder to a GitHub repo (branch `main`).
2. Open the **Actions** tab -> latest "Build mod" run -> download artifact `gambler-better-26.3`.
3. Unzip it and put `gambler-better-1.0.0.jar` in your mods folder (Dawn profile: Fabric, 26.3, plus Fabric API).

## Make a release
`git tag v1.0.0 && git push --tags` -> the jar is attached to a GitHub Release automatically.

## Commands
/gb stats | top | reset | export | limit <n> | confirm <n> | hud | yes | no | reload

Edit `config/gambler-better.json` (`receivedRegex` / `sentRegex`) to match the server's real /pay messages.
