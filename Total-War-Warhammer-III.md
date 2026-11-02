<img src="https://raw.githubusercontent.com/steve1316/steam-workshop-modding-dashboard/main/src/assets/games/wh3.png" width="96" align="right" alt="Total War: Warhammer III logo">

# Total War: Warhammer III

> **Game id** `total_war_warhammer_3` · **URL slug** `/warhammer_3` · **Steam app** [`1142710`](https://store.steampowered.com/app/1142710/Total_War_WARHAMMER_III/) · **Translates** Chinese → English

Warhammer III support is built around **translation mods**: your own Workshop items that translate one or more Cathay-themed parent mods. On top of the shared translation page it rebuilds `.pack` files with RPFM, publishes to the Workshop with SteamCMD, and manages the compatibility-pack registry of the external `totalwar-modding` toolkit.

![Warhammer III translation page](https://raw.githubusercontent.com/steve1316/steam-workshop-modding-dashboard/main/docs/screenshots/wh3-translation.png)

## Contents

- [Features](#-features)
- [Pages](#-pages)
- [The totalwar-modding toolkit](#-the-totalwar-modding-toolkit)
- [Translation mods](#-translation-mods)
- [Source strings and drift](#-source-strings-and-drift)
- [Base glossary from vanilla text](#-base-glossary-from-vanilla-text)
- [Translate Names](#-translate-names)
- [Sync and pack rebuild](#-sync-and-pack-rebuild)
- [Snapshots](#-snapshots)
- [Compatibility packs, Runner and Workshop publishing](#-compatibility-packs-runner-and-workshop-publishing)
- [Current limitations](#-current-limitations)
- [Settings](#-settings)
- [Prerequisites](#-prerequisites)

## ✨ Features

- Translation mods that track one or more parent Workshop mods, with **drift detection** when a parent updates
- Base glossary built from vanilla English / Chinese / Korean loc files
- Staged **Translate Names** (units → skills → places → other), with a glossary review after each stage
- Sync writes `.loc.tsv` files and **rebuilds the translation `.pack` with RPFM**
- **Publish to Steam Workshop** through SteamCMD, one pack at a time or all packs in one batch
- Supported-mods registry editor, helper-script runner and registry validation for the external `totalwar-modding` toolkit

## 🧭 Pages

| Route | Page |
| --- | --- |
| `/warhammer_3/dashboard` | Translation mods and compatibility packs |
| `/warhammer_3/translation/:workshopId` | The shared translation page for one translation mod |
| `/warhammer_3/glossary` | Base glossary browser |
| `/warhammer_3/supported-mods` | Supported Mods registry, plus `/new` and `/edit/:packageName` |
| `/warhammer_3/runner` | Helper script runner |

## 🧰 The totalwar-modding toolkit

WH3 support is tied to the external **`totalwar-modding`** repository:

| Folder | Holds |
| --- | --- |
| `helper_scripts/` | `rpfm_cli.exe`, the WH3 schemas, generator scripts and the `SUPPORTED_MODS` registry |
| `warhammer3_mods/` | The translation mods' loose `.loc.tsv` sources |

> [!IMPORTANT]
> The backend expects that repo's current layout. Moving its `data/` registries or its `generators` scripts breaks the Supported Mods page and the Runner.

## 📦 Translation mods

A translation mod is your own Workshop item that translates one or more **parent** mods. The mods are registered in `backend/games/total_war_warhammer_3/translation/mods.py`. Each entry has these fields:

| Field | Meaning |
| --- | --- |
| `workshop_id` | Your translation mod's Workshop id |
| `display_name` | Name shown on the dashboard card |
| `parent_workshop_ids` | A list, so one translation can cover a whole collection |
| `local_source_dir` | Where your `.loc.tsv` files live |
| `prefix` | File-name prefix that controls load order |

The Dashboard lists these as cards with progress, a stale-row segment and a **Needs Sync** badge.

![Warhammer III translation mods](https://raw.githubusercontent.com/steve1316/steam-workshop-modding-dashboard/main/docs/screenshots/wh3-translation-mods.png)

## 🔀 Source strings and drift

- Each parent's `.pack` is extracted with `rpfm_cli` from the Workshop folder (app id `1142710`). The extract is cached until the pack's modification time changes.
- Your existing translations come from the local `.loc.tsv` files. File names are matched to the parent's file names with the load-order prefix (`@@`, `!!!`) removed.
- A **parent snapshot** stores a SHA-256 hash of each parent string. When a parent mod updates:

| Change in the parent | Shown as |
| --- | --- |
| Source text of a key changed | **Pending** (stale) |
| New key added | **Missing** |
| Key removed (orphan) | Hidden from the table, pruned from disk on Sync |

## 📚 Base glossary from vanilla text

```bash
python -m backend.games.total_war_warhammer_3.translation.base_glossary --vanilla-root <dir> [--out <path>]
```

The command reads these extracted vanilla files:

- `vanilla_text_en/db/*.loc.tsv`
- `vanilla_text_cn/text/localisation__.loc.tsv`
- `vanilla_text_kr/text/localisation__.loc.tsv`

It builds an English / Chinese / Korean glossary of unit stats, unit attributes, common UI terms and region names.

> [!NOTE]
> The vanilla files are kept local and gitignored. Region names appear on the Glossary page, but they are not sent in prompts.

## 🏷 Translate Names

Translating names first keeps the rest of the text consistent. The **Translate Names** split button runs name keys in four stages, and a batch never mixes stages:

```mermaid
flowchart LR
    A["Stage 1<br/>Units & Lords"] --> B["Stage 2<br/>Skills & Abilities"] --> C["Stage 3<br/>Buildings & Locations"] --> D["Stage 4<br/>Items, Traits, Techs & Rituals"]
```

After each stage, the translated names are turned into glossary suggestions. A review modal then offers **Continue to &lt;next stage&gt;** or **Finish**. Closing the modal pauses the run and shows a Continue / Stop banner.

The same menu has **Suggest from Translated Names**, which proposes glossary terms from names that are already translated but not in the glossary.

> [!TIP]
> Turn on the per-mod option **"Also send translated names that aren't in the glossary"** to add those names to every prompt.

## 🔄 Sync and pack rebuild

**Sync Changes** runs these steps in order:

1. Takes a snapshot.
2. Prunes orphan keys.
3. Writes every translation into your `.loc.tsv` files.
   - Only the matching rows are edited, and new keys are appended.
   - Real newlines and tabs are escaped as `\\n` / `\\t`, the escaping RPFM expects.
   - A missing file is created with the mod's prefix.
4. Re-baselines the parent snapshot, so stale rows become Synced.
5. **Rebuilds the translation `.pack`**.
   - The TSVs are checked first, so a malformed row cannot corrupt the pack.
   - Then `rpfm_cli` replaces the pack's `text/` folder inside the mod's Workshop content folder.

> [!NOTE]
> A failed rebuild is shown as a warning, and the sync itself still succeeds.

## 🕓 Snapshots

<table>
  <tr>
    <th>Captured</th>
    <th>Taken automatically before</th>
  </tr>
  <tr>
    <td>

- translations
- the parent snapshot
- API responses
- the mod glossary
- the full text of every `.loc.tsv` file

</td>
    <td>

- sync
- clearing translations
- restore
- glossary apply-all
- accepting suggestions
- deleting the glossary

</td>
  </tr>
</table>

You can also save labeled snapshots. The last **20** are kept per mod, and restoring one takes a safety snapshot first.

<details>
<summary><b>📁 Storage layout</b></summary>

```text
backend/storage/games/total_war_warhammer_3/
  glossary.json                  base glossary built from vanilla text
  parent_pack_cache/<parent_id>/ cached RPFM extracts of parent packs
  mods/<translation_workshop_id>/
                                 translations, parent_snapshot, glossary, suggestions,
                                 api_responses, prompt_options, snapshots/, ...
```

</details>

## 🚚 Compatibility packs, Runner and Workshop publishing

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/steve1316/steam-workshop-modding-dashboard/main/docs/screenshots/wh3-dashboard.png" alt="Warhammer III pack mods"></td>
    <td><img src="https://raw.githubusercontent.com/steve1316/steam-workshop-modding-dashboard/main/docs/screenshots/wh3-supported-mods.png" alt="Supported Mods registry with validation"></td>
    <td><img src="https://raw.githubusercontent.com/steve1316/steam-workshop-modding-dashboard/main/docs/screenshots/wh3-runner.png" alt="Helper script runner"></td>
  </tr>
  <tr>
    <td align="center">Pack mods: Rebuild / Publish</td>
    <td align="center">Supported Mods + validation</td>
    <td align="center">Script Runner</td>
  </tr>
</table>

### Pack Mods

Each pack card on the Dashboard has a preview, last-updated time, Steam link, open folder, **Rebuild** (runs the matching helper script) and **Publish**. The header has **Rebuild All** and **Publish All**.

### Supported Mods

A form editor for `helper_scripts/data/supported_mods.py`.

- It covers basics, modified attributes (autocompleted from `SUPPORTED_EFFECTS`), pattern overrides, character overrides and ignore-generation.
- Writes use `libcst`, so comments and formatting are kept.
- Every write backs up the file first and restores it if the result fails to load.
- A validation panel flags modified attributes that are not a known effect category, and mod paths that are missing on disk.

### Runner

Runs the helper scripts one at a time and streams their output into a shared terminal, with cancel. Each script's progress also shows on its Runner card.

<details>
<summary>Available scripts</summary>

- `update_dynamic_rors`
- `update_double_unit_size`
- `update_modified_attribute_mods`
- `process_main_units_tables`
- `glf_inner_join`
- `update_ttc_compat`
- `update`

</details>

### Publish to Workshop

Runs `steamcmd +workshop_build_item` with a minimal VDF. Only the content and an optional change note are uploaded, so the existing title, description and tags stay as they are. **Publish All** publishes several packs in sequence with one shared change note, and shows each pack's progress.

> [!IMPORTANT]
> No password is stored. Log in once with `steamcmd +login <username>` to cache Steam Guard, and SteamCMD reuses that session.

## 🚧 Current limitations

> [!WARNING]
> - WH3 translation uses the provider picked in Settings, but Manual mode is Chrono Ark only. Batches are not streamed, so a run cannot be cancelled mid-batch.
> - The Mod Context panel and the per-mod language overrides are saved, but they are not yet used in WH3 prompts.
> - The list of translation mods, the Dashboard pack list and the Runner script list are hard-coded. To add an entry, edit the code.

## 🔧 Settings

| Variable | Default | Description |
| --- | --- | --- |
| `SWMT_TW3_HELPER_PATH` | | Path to `totalwar-modding/helper_scripts` |
| `SWMT_TW3_RPFM_CLI_PATH` | | `rpfm_cli.exe`. Defaults to `<helper_scripts>/rpfm_cli.exe`, and the `schemas/` folder must sit next to it. |
| `SWMT_TW3_STEAM_LIBRARY_DRIVE` | | Drive that holds `SteamLibrary`, e.g. `F:` |
| `SWMT_STEAMCMD_PATH` | | `steamcmd.exe`. Leave it empty to disable publishing, or use **Install SteamCMD** in Settings. |
| `SWMT_STEAM_USERNAME` | | Steam account for publishing (no password stored) |

These can be set on the Settings page or in `backend/.env`:

```env
# backend/.env
SWMT_TW3_HELPER_PATH=C:\path\to\totalwar-modding\helper_scripts
SWMT_TW3_STEAM_LIBRARY_DRIVE=F:
```

## 📋 Prerequisites

- [ ] Total War: Warhammer III installed through Steam
- [ ] The parent mods subscribed and downloaded
- [ ] A local checkout of `totalwar-modding`, which provides the helper scripts, `rpfm_cli.exe` and schemas
- [ ] SteamCMD, only if you want to publish
