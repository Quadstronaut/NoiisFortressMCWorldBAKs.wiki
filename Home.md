# NoiisFortressMCWorldBAKs

Full world backups from the Noii's Fortress Minecraft servers, archived here so players can keep their builds after the servers closed.

**Status:** Archive — servers are offline; no active development. Backups are provided as-is.

---

## What's here

Two modded Minecraft world backups, each split into multiple `.zip.part` files hosted in GitHub Releases (GitHub's file size limit requires splitting):

| World | Theme | Size | Release |
|---|---|---|---|
| AOT Helos | Attack on Titan | ~4.0 GB (3 parts) | [aot-helos](https://github.com/Quadstronaut/NoiisFortressMCWorldBAKs/releases/tag/aot-helos) |
| JoJo Winds of Requiem | JoJo's Bizarre Adventure | ~5.8 GB (4 parts) | [jojo-winds-of-requiem](https://github.com/Quadstronaut/NoiisFortressMCWorldBAKs/releases/tag/jojo-winds-of-requiem) |

Both worlds are **modded** — they require the matching modpack to load properly and will not work in vanilla Minecraft.

---

## How to download and load a world

**Step 1 — Download all parts.**
Go to the release page for the world you want. Expand "Assets" and download every `.part` file listed.

**Step 2 — Combine the parts into one zip.**

On Windows (PowerShell or Command Prompt, run from your Downloads folder):
```
# AOT Helos
copy /b AOT-Helos.zip.partaa+AOT-Helos.zip.partab+AOT-Helos.zip.partac AOT-Helos.zip

# JoJo Winds of Requiem
copy /b JoJo-Winds-of-Requiem.zip.partaa+JoJo-Winds-of-Requiem.zip.partab+JoJo-Winds-of-Requiem.zip.partac+JoJo-Winds-of-Requiem.zip.partad JoJo-Winds-of-Requiem.zip
```

On macOS / Linux (Terminal, run from your Downloads folder):
```bash
# AOT Helos
cat AOT-Helos.zip.part* > AOT-Helos.zip

# JoJo Winds of Requiem
cat JoJo-Winds-of-Requiem.zip.part* > JoJo-Winds-of-Requiem.zip
```

**Step 3 — Extract the zip** using 7-Zip, WinRAR, or your OS's built-in extractor.

**Step 4 — Place the world folder** in your Minecraft saves directory:

| OS | Path |
|---|---|
| Windows | `%appdata%\.minecraft\saves\` |
| macOS | `~/Library/Application Support/minecraft/saves/` |
| Linux | `~/.minecraft/saves/` |

For a **singleplayer** load: start Minecraft with the matching modpack, then select the world from the Singleplayer menu.

For a **self-hosted server**: place the world folder in your server directory and set `level-name` in `server.properties` to match the folder name.

---

## As-is notice

These backups are provided as a courtesy to former players. They are offered as-is, with no guarantee of ongoing support or updates. The servers are permanently offline.

Questions? The former community Discord linked in the repo README may have players who can help with setup.
