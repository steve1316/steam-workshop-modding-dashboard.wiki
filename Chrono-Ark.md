<img src="https://raw.githubusercontent.com/steve1316/steam-workshop-modding-dashboard/main/src/assets/games/chrono_ark.png" width="96" align="right" alt="Chrono Ark logo">

# Chrono Ark

> **Game id** `chrono_ark` · **URL slug** `/chrono_ark` · **Steam app** [`1188930`](https://store.steampowered.com/app/1188930/Chrono_Ark/) · **Translates** Korean / Chinese / Japanese / Chinese-TW → English

Chrono Ark support covers **every Workshop mod you have installed**. The dashboard finds them on its own, pulls their strings out of CSV, .NET DLL and GData JSON files, and writes the translations straight back into the mod's files.

![Chrono Ark translation page](https://raw.githubusercontent.com/steve1316/steam-workshop-modding-dashboard/main/docs/screenshots/chrono-ark-translation.png)

## Contents

- [Features](#-features)
- [Pages](#-pages)
- [Mod discovery and extraction](#-mod-discovery-and-extraction)
- [Dashboard](#-dashboard)
- [Sync and export](#-sync-and-export)
- [History, translation memory and statistics](#-history-translation-memory-and-statistics)
- [Settings](#-settings)
- [Prerequisites](#-prerequisites)
- [CLI](#-cli)

## ✨ Features

- Automatic discovery of every installed Workshop mod
- String extraction from localization **CSV** files, **.NET DLLs** and **GData JSON**
- Sync writes translations back into the mod's CSV / GData files, with originals backed up for a clean re-sync
- Duplicate CSV consolidation, translation memory cache, per-mod source/target language overrides
- Dashboard-wide **Estimate Total Cost** and a **Statistics** page
- Works with **every** translation provider: Claude, OpenAI, DeepL, Ollama, llama.cpp and Manual

## 🧭 Pages

| Route | Page |
| --- | --- |
| `/chrono_ark/dashboard` | Card grid of every installed mod |
| `/chrono_ark/translation/:modId` | The shared translation page for one mod |
| `/chrono_ark/glossary` | Base-game glossary browser |
| `/chrono_ark/statistics` | Global progress and translation memory stats |

## 🔍 Mod discovery and extraction

The adapter scans the Workshop folder (app id `1188930`). For each mod it reads `ChronoArkMod.json` and finds these localization resources:

| Source | Extractor | What it reads |
| --- | --- | --- |
| **CSV** | `csv_extractor.py` | `Localization/*.csv`. Handles UTF-8 BOM, rows split across lines, and columns shifted into the wrong language (checked by the script of the text). |
| **DLL** | `dll_extractor.py` | `Assemblies/*.dll`, read with `dotnetfile` without running .NET. Pulls strings from the user-strings heap and uses IL analysis to find key/value `ldstr` pairs. Framework DLLs such as Harmony are skipped. |
| **GData** | `gdata_extractor.py` | `gdata/Add/*.json` Game Data Editor objects (skills, buffs, equipment, characters, dialogue arrays), mapped to CSV-style keys. |

Duplicates across CSV and GData are removed. The source language is detected **per string** in this order:

```text
Chinese  >  Korean  >  Japanese  >  Chinese-TW
```

> [!TIP]
> Each mod can override its source and target language from the translation page if detection picks the wrong one.

## 🗂 Dashboard

A card grid of every installed mod. Each card shows:

- a progress bar
- remaining string count
- the mod's format (CSV or DLL)
- a **Needs sync** badge when there is unsynced work

**Refresh** rescans the Workshop folder and streams progress. **Estimate Total Cost** prices a full translation of every mod with the current provider.

> [!NOTE]
> Mods listed in `SWMT_IGNORED_MODS` are hidden from the dashboard.

![Chrono Ark dashboard](https://raw.githubusercontent.com/steve1316/steam-workshop-modding-dashboard/main/docs/screenshots/chrono-ark-dashboard.png)

## 🔄 Sync and export

| Action | What it does |
| --- | --- |
| **Sync Changes** | Writes translations directly into the mod's CSV and GData files. The originals are backed up first. |
| **Re-sync** | Restores the backed-up originals and writes again from a clean base. |
| **Reset** | Restores the original CSV / GData files and clears the mod's translations and progress. |

If a mod has more than one CSV for the same language, sync merges them into one canonical file.

> [!NOTE]
> **Reset** takes a "Before reset" backup first, and it keeps the mod's glossary, character context and history. To undo it, restore that backup from History and Sync again.

## 🕓 History, translation memory and statistics

- **Automatic backups** are taken before manual edits, sync, clearing translations, glossary changes, replace operations and accepting suggestions. You can also save labeled snapshots. The last **20** are kept per mod, and any of them can be restored.
- **Translation memory** is a cache keyed by a hash of the source text, so the same source string in different mods reuses its translation.
- **Statistics** shows global progress, translation memory size and cache hits.

<details>
<summary><b>📁 Storage layout</b></summary>

```text
backend/storage/games/chrono_ark/
  glossary.json                  base-game glossary
  translation_memory.json
  mods/<workshop_id>/            translations, glossary, suggestions, progress,
                                 context, settings, history/, original_csvs/, ...
```

</details>

## 🔧 Settings

These are read from `backend/.env` only. They are not on the Settings page.

| Variable | Default | Description |
| --- | --- | --- |
| `SWMT_BASE_GAME_PATH` | `F:\SteamLibrary\steamapps\common\Chrono Ark\ChronoArk_Data\StreamingAssets` | Base game data |
| `SWMT_WORKSHOP_PATH` | `F:\SteamLibrary\steamapps\workshop\content\1188930` | Chrono Ark Workshop content |

`SWMT_GLOSSARY_CATEGORIES` (default `characters,mechanics`) picks which base-glossary categories are sent in prompts. It is listed with the other shared settings in the [README](https://github.com/steve1316/steam-workshop-modding-dashboard#-configuration).

```env
# backend/.env
SWMT_BASE_GAME_PATH=C:\path\to\SteamLibrary\steamapps\common\Chrono Ark\ChronoArk_Data\StreamingAssets
SWMT_WORKSHOP_PATH=C:\path\to\SteamLibrary\steamapps\workshop\content\1188930
```

## 📋 Prerequisites

- [ ] Chrono Ark installed through Steam
- [ ] The Workshop mods you want to translate subscribed and downloaded
- [ ] The two paths above set in `backend/.env`

## 💻 CLI

The backend has a CLI for headless Chrono Ark work. Pass `--game <id>` to target a game other than the active one.

```bash
python -m backend.cli extract --base-game       # Extract base game strings (or --mod <id> / --all-mods)
python -m backend.cli translate --mod <id>      # Translate a mod (--provider claude|openai|deepl, --dry-run)
python -m backend.cli status [--mod <id>]       # Show translation status
python -m backend.cli glossary --show           # Display the glossary (or --build / --add SOURCE ENGLISH)
python -m backend.cli export --mod <id>         # Write saved translations into the mod's files
```
