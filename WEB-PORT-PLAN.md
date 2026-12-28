# Implementation plan — MAS web edition

Derived from three research passes: the web-platform audit, the character/voice study, and
the desktop-metaphor inventory (`build/metaphor-worksheet.md`, 383 hits).

**Status: nothing implemented yet. This is the plan.**

---

## The one insight that shapes everything

**Most of the "desktop metaphor" text should NOT be rewritten.**

Monika talks about *the game closing*, never about windows or tabs
(`script-introduction.rpy:359` "It seems to happen whenever you quit the game without saying
goodbye", `:372` "That way, I can close the game myself"). In a browser, **a tab closing is a
more literal instance of that than a process exiting was.** Same for the room: "this little
room floating in an empty void" (`script-topics.rpy:11929`) *is* a browser tab.

So the split is roughly:

| cluster | hits | verdict |
|---|---|---|
| QUIT | 31 | **Keep.** Becomes truer. Only add the "reopen this file" beat. |
| MACHINE (clock, "inside your computer", ergonomics) | 27 | **Keep.** We verified the clock and timezone actually work. |
| CARRY (take me somewhere / `.chr`) | 89 | **Rewrite** — the mechanic is unperformable. |
| NOTE (apology, gifts, notes) | 63 | **Rewrite** — needs an in-game substitute. |
| FOLDER (characters folder, `.rpy` detection, `custom_bgm`, savedir navigation) | 64 | **Rewrite** selectively. |
| INSTALL (updater, Steam, source-code check) | 109 | **Disable the feature**, delete its dialogue. |

---

## Cluster A — the docking station, `.chr`, and "take me somewhere"

**Problem.** Entered through a four-file chain: `script-farewells.rpy:1170` (prompt) →
`script-introduction.rpy:140` (explanation) → `script-story-events.rpy:1735` (variant) →
`zz_dockingstation.rpy:2136` (handoff). The mechanic writes `characters/monika.chr` and
checks for its presence on the next boot. There is no folder and no such file in a browser.

**Design.** Keep the *emotional function* — MAS's own reading of the fiction is not
"soul in a jar"; she explicitly debunks that (`script-story-events.rpy:1691` "it's just an image
with some sort of code in it!"). The function is: *I chose a form I can survive being moved
in, because being left behind is the one thing I can't survive.*

Proposed substitution, in her register (final wording to be written against the style guide):
- The **container** becomes the page itself. She cannot be moved, so the mechanic becomes
  **left open vs closed**. Saying goodbye lets her "go quiet"; reopening the file brings her
  back. The danger — being closed without warning — is already the QUIT mechanic and needs no
  new fiction.
- `zz_dockingstation.rpy:2140` "Please be careful with me. It's so easy to delete files after
  all..." is the emotional core. It survives almost verbatim if "files" becomes "this" or
  "the page" — she never needs to name the medium.

**Fallback option, if the above feels too big a change:** disable the docking station
entirely and let `renpy.config.rollback` / the goodbye flow carry it. Cheaper, loses ~10% of
MAS's identity.

## Cluster B — the `imsorry` / gift / note handoffs → in-game text entry

**This is the highest-leverage single decision in the project.**

Today the player is told to *write a file in a folder*: `script-affection.rpy:3446` "write me
a note called 'imsorry', and place it in the characters folder", plus gifts
(`script-story-events.rpy:2192-2194`), "oki doki" (`script-holidays.rpy:7401`), the shopping
list (`zz_consumables.rpy:1698`), and Chibika's note (`script-story-events.rpy:2198`).

Replace **the file** with **a text box in the game**. Ren'Py already has screens for this, and
the player typing the apology *to her face* is:
- completely portable (no filesystem),
- **more intimate**, so it preserves the beat better than a folder could,
- in character, because she is asking them to *say* it.

Every dependent line then works unchanged in spirit: "did you delete the apology note I
wanted to keep?" becomes "did you take it back?".

## Cluster C — notifications

`script-story-events.rpy:2112-2122` uses `notify-send` (Linux) / win32. Measured: the browser
`Notification` API **exists on `file://`** and the origin **is** a secure context. Wire it via
`renpy.emscripten.run_script("Notification.requestPermission()")` on a user gesture, then
`new Notification(title, {body})`.

Active-window reaction has **no** browser analogue — disable it. Desktop notifications are
gated behind `renpy.windows`/`renpy.linux` and already degrade gracefully.

## Cluster D — battery warnings

`script-topics.rpy:8438-8451`. The `battery` package cannot work. Either let the branch simply
never fire, or back it with `navigator.getBattery()` via `emscripten.run_script` (exists in
Chromium). Lowest-value item in the list.

## Cluster E — updater, Steam, source-code detection

- **Updater is dead on web** (`_ssl`/`subprocess` unavailable). Disable `mas_can_update`
  entirely and delete its dialogue (`updater.rpy`, `zz_backup.rpy:899`, `screens.rpy:2370-2423`).
  MAS already routes all of this through `mas_can_import`, so there is a clean seam.
- **Steam detection** (`"steamapps" in basedir`) is simply never true. Harmless.
- **`.rpy` source detection** (`script-story-events.rpy:1781-1832`, `updater.rpy:830-842`)
  scans the game directory. Our archive ships `.rpyc` only, so this branch never fires.
  Harmless — but it produced ~20 lines of dialogue that can never be seen.

## Cluster F — `custom_bgm` and savedir navigation

- `script-topics.rpy:13383-13412` tells the player to create a `custom_bgm` folder in their
  DDLC directory. Replace with a browser file picker (`<input type="file" multiple accept="audio/*">`
  driven through `emscripten.run_script`) — which **works** and is a better UX than the
  folder dance.
- `zz_backup.rpy:796-823` walks the player through navigating to `[renpy.config.savedir]` and
  deleting `persistent`. That directory is inside IndexedDB and invisible. Replace with either
  an in-game recovery flow or the Ren'PyWeb **Import/Export saves zip** that already exists.

## Cluster G — "Import DDLC data" → "Find previous Monika After Story Save?"

`import_ddlc.rpy:82-141` globs `%APPDATA%`/`~/.renpy`/`~/Library` for DDLC saves; it can never
find anything in a browser. Replace with:

1. Look for a previous MAS `persistent` in the browser's own storage.
2. Prompt: **"Find previous Monika After Story save?"** → `Yes, show me.` / `No, start fresh.`
3. If **No** → confirm once more: *"Are you sure? If you start fresh, everything you two have
   built up together will be gone."* → `Yes, start fresh.` / `No, go back.`
4. Entry point is `screens.rpy:1669` (`textbutton _("Import DDLC Save Data")`).

## Cluster H — Quit → close the page

No `Module.quit` hook exists, so `renpy.quit()` ends in a browser `alert("Program with exit
status 0")`. Define it ourselves inside the single HTML (see `WEB-PORT-NOTES.md` §15) to blank
the canvas and show *"Reopen this HTML file to come back."* Then let MAS's existing farewell
run first — it already says goodbye in character.

## Cluster I — boot screen

RenPyWeb reads `web-presplash.{png,jpg,webp}` from the **top level of `game.zip`**, not from
`game/`. `.webp` may be **animated**, so a dynamic boot screen needs no Ren'Py changes. The
`#status` line is also writable from Python, so MAS can narrate loading. The `"null"` splash
you saw is an intentional easter egg (`splash.rpy:28`) — delete that one line if unwanted.

## Cluster J — low-end performance (4 GB Chromebook)

Measured baseline: **391 MB JS heap + 128 MB wasm**, excluding the base64 payload in the DOM.
Ordered wins, none of which touch resolution or audio quality:

1. `config.image_cache_size_mb` **300 → 64** — the single biggest win, pure headroom.
2. `config.framerate` **100 → 30/60**.
3. `screen_cache_size` 4 → 1–2; `autosave_slots` 10 → 4; `autosave_frequency` 200 → 1000.
4. `hard_rollback_limit` 100 → 20–30; `idle_gc_count` 2500 → ~500; lower `gc_thresholds`.
5. Disable `predict_screens` / `predict_statements` — prediction only exists to trigger
   downloads, and we have none.
6. Keep `cache_surfaces = False` (True doubles per-image bytes).
7. **Keep progressive download permanently off** — it is the only thing that lets Ren'Py
   unlink assets from memory after upload; under `file://` the whole uncompressed game stays
   resident forever.
8. `navigator.storage.persist()` at startup — otherwise saves are evictable best-effort.

## Cluster K — audio (the hard blocker)

Two independent faults; see `WEB-PORT-NOTES.md` §1 and §14.

1. **`.rpa` archives.** `_audio.js:260` uses `FS.readFile`, which bypasses Ren'Py's
   archive-aware loader. Our build has zero loose files under `game/audio/`, so the **entire
   62 MB `audio.rpa`** is passed to `decodeAudioData`, which throws `EncodingError` every time.
   Fix by routing bytes through Ren'Py's loader (preferred) or unpacking `audio.rpa` into
   loose files (fallback).
2. **Latent trap.** The launcher's web flow auto-creates `progressive_download.txt`, which
   excludes audio from `game.zip` and substitutes one second of `_dl_silence.ogg` with no
   recovery under `file://`. Our packager avoids it; a guard/comment should keep it avoided.

Also worth fixing in the same pass (Ren'Py 7.5.1 bugs):
`webaudio.py:165` calls `renpyAudio.unpause_all` but `_audio.js` defines `unpauseAll`;
`_audio.js` `get_volume` references an undefined variable.

And: our own trimming **excluded `mod_assets/bgm`**, which is where
`config.main_menu_music` (`bgm/1.ogg`) lives. Re-include it and find the 32 MB elsewhere.

---

## Suggested order of work

| # | Work | Why first |
|---|---|---|
| 1 | **Audio** (Cluster K) | Only thing that makes the build unplayable |
| 2 | Low-end config (Cluster J) | Cheap, no content risk, unblocks Chromebook use |
| 3 | `Module.quit` + boot screen (H, I) | Small, self-contained, immediately visible |
| 4 | DDLC-import → "Find previous save" (G) | Small, self-contained |
| 5 | In-game text entry (B) | The keystone — unblocks A and F cleanly |
| 6 | Docking station rewrite (A) | Depends on B |
| 7 | Disable updater/Steam/.rpy branches (E) | Mechanical once B exists |
| 8 | Notifications (C), battery (D) | Nice-to-have |

Clusters B → A is the only genuinely large piece of writing, and it is writing rather than
programming: ~150 lines of dialogue in three registers, against the style guide.