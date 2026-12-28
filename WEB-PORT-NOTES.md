# Web-port research findings — MAS in a single HTML file

Status: **research only. Nothing in the build or the game was edited.**
Date: 2026-10-03

Everything below was measured on this machine against the working build, not inferred.

---

## 1. AUDIO — root cause found, and it is not what it looks like

### What is *not* wrong

I instrumented `AudioContext` before any page script ran and watched the whole boot:

```
AudioContext created: 1
state:        "running"        (not suspended)
sample rate:  48000
can_play_types: "Can play audio/ogg", "Can play audio/mp3"
```

So the WebAudio backend loads, the context unlocks, and Chromium reports it can decode both
of MAS's formats. My first hypothesis — that `renpy/common/**` needed to sit at the archive
root because `renpy.config.search_prefixes == ["", "images/"]` — was **wrong**. Mapping it
there makes Ren'Py load its own standard-library scripts (`00gui.rpy`, `00gamemenu.rpy`,
`00start.rpy`…) as game scripts; they collide with MAS's own GUI and **the game aborts at
startup** (stuck on the Ren'Py loading screen, status `Bye!`). The packager is reverted;
`_audio.js` loads correctly from `renpy/`.

### What *is* wrong

Once I clicked through to a point where MAS actually issues play commands:

```
decode attempts: 5
decode failures: 5
errors:          EncodingError: Unable to decode audio data   (x5)
createBufferSource calls: 0
```

And the payload tells the whole story. I captured the exact bytes handed to the decoder:

```
byteLength = 65683283
head       = [82,80,65,45,51,46,48,32, ...]   ->  "RPA-3.0 "
```

**65,683,283 bytes is DDLC's `audio.rpa`, whole.** `renpy/common/_audio.js:260-261` does:

```js
const array = FS.readFile(file);
context.decodeAudioData(array.buffer, (buffer) => { ... });
```

`FS.readFile` reads the **raw emscripten MEMFS**, bypassing Ren'Py's archive-aware loader.
Our archive contains **zero loose files under `game/audio/`** — all music and most sound
effects live inside `game/audio.rpa` (a Ren'Py archive). So the path resolves to the
archive, and the whole 62 MB blob is handed to `decodeAudioData`, which fails.

**Diagnosis:** Ren'Py 7.5.1's webaudio backend only works when audio exists as *loose files*
in the emscripten filesystem. DDLC and MAS store it in `.rpa` archives, so **every music
track and most sound effects fail**. A known-good WAV decodes fine in the same context
(`wav OK ch=1 sr=48000`), so the decoder path itself is healthy.

### Two fixes

| | Approach | Trade-off |
|---|---|---|
| **A (preferred)** | Patch `_audio.js` (we ship it, so we own it) to fetch bytes through Ren'Py's loader instead of `FS.readFile`. `webaudio.py:305-316` injects the file via `emscripten.run_script(js)`, so a byte-provider can be registered alongside. | Small, contained, keeps `.rpa` packing |
| **B (fallback)** | Extract `audio.rpa` into loose files at build time. | Zero code change, +zip overhead, many small entries |

Both must be validated by re-running the decode probe and confirming `played > 0`.

### Related

- `_audio.js:28` creates the AudioContext at load time; `_audio.js` bottom and
  `start_playing` both call `context.resume()`, so autoplay policy is handled — but the
  first user gesture should still be encouraged with an overlay.
- `config.webaudio_required_types = ["audio/ogg", "audio/mp3"]` (`renpy/config.py:1184`).
  Chromium: `audio/ogg` → `"maybe"`, `audio/mpeg` → `"probably"`. Safari would fail the
  OGG half, so `config.webaudio_required_types` needs review for Safari.
- 25 loose `.ogg` files already exist in our archive (`_silence.ogg`, `illurock.opus`,
  poem-game sounds, MAS's own sounds) — those are the ones most likely to work today.

---

## 2. Time and date

The **browser** is correct:

```
jsLocal: Sat Oct 03 2026 11:50:35 GMT-0700 (Pacific Daylight Time)
offset:  420        Intl timezone: America/Los_Angeles
```

Python-side time **inside the wasm is still unverified** — the `renpy_exec` bridge did not
respond on the MAS build (see §7), so I could not read `datetime.datetime.now()` or
`time.tzname` from inside the game. MAS is extremely date-driven (birthdays, holidays,
session length, `pytz`/`tzlocal` at `definitions.rpy:4382-4383`), so this must be confirmed
before trusting any date logic. **Open question, not a finding.**

---

## 3. Saves — what is actually implemented

There is **no `localStorage` anywhere** in the build. Persistence is:

- `index.html:557-580` mounts IDBFS over the save directory:
  `FS.mkdir('/home/web_user/.renpy')` then `FS.mount(IDBFS, {}, '/home/web_user/.renpy')`.
- Ren'Py drives the write-back itself: `renpy/savelocation.py:105` `FileLocation.sync()`
  calls `emscripten.syncfs()` "when the HOME filesystem was changed"; `loadsave.py:468`
  does the same after autosave.
- **Direction matters and is easy to get wrong:** `FS.syncfs(true, cb)` *populates* from
  IndexedDB (that is the boot call); only `FS.syncfs(false, cb)` writes back.

Verified empirically on a stock Ren'Py 7.5.1 sample build from `file://`: after
`renpy.save('probesave')`, IndexedDB held `persistent` and `probesave-LT1.save`; after
closing the page and reloading, both were still present. I have **not yet repeated this on
the MAS build** — its `/home/web_user/.renpy` was empty at the time I looked, because no
save had been made yet in that session. **Open.**

MAS also has its own save-backup layer (`zz_backup.rpy`) that rotates `.bak` copies of
`persistent` / `db.mcal` / `1-1.save` using `os.listdir`/`shutil` — that needs a web
equivalent or removal.

---

## 4. The "null" splash phrase

**Not yet reproduced.** The Ren'Py default loading screen is visible during startup (the
purple "Ren'Py loading..." artwork) and shows the engine's own splash text. Candidates to
check: `renpy.config.splash_text` in 7.5.x, MAS's `splash.rpy` / `label splashscreen`, and
the RenPyWeb shell's `<div id="presplash">` / `web-presplash` handling. Because the bridge
is unusable (§7) I could not read `config.splash_text` directly. **Open — but almost
certainly a missing/None config string being interpolated.**

Related ask — a more dynamic boot screen. The RenPyWeb shell supports a presplash image
(`web-presplash.jpg`, generated by the launcher) and the status text is written to
`<div id="status">`; `index.html` also has `presplashEnd()` which removes the presplash div.
A MAS-specific animated boot screen is feasible: generate a custom presplash and/or drive
the status line from Python via `renpy_exec`.

---

## 5. Memory and low-end performance

Measured on the current 452 MB build, Chromium 151:

```
JS heap used : 391 MB
wasm heap    : 128 MB
renderer     : WebKit WebGL (software; no GPU in this environment)
```

That is ~520 MB before the game's own decoded textures, and it does **not** yet include the
452 MB of base64 payload sitting in the DOM. On a 4 GB Chromebook this is the dominant
risk, and the base64 encoding is pure overhead: it inflates the payload by 33% and forces
the browser to hold a ~600 MB text node plus the decoded `Uint8Array`.

**Levers that do not touch resolution or audio quality** (all need validating):
- `config.image_cache_size` (MAS sets 64), `config.image_load_cache_size`
- `config.hardware_video_acceleration`, `config.gl_models`, `config.gl_texture_*`
- `config.performance_vs_quality` if it exists in 7.5.1
- Reducing the *base64 overhead* itself: chunk size, or avoiding base64 for the archive
- Serving `game.zip` progressively instead of inlining it (trades "one file" for memory)
- Emscripten `INITIAL_MEMORY`/`ALLOW_MEMORY_GROWTH` are baked into `index.wasm` and cannot
  be changed without rebuilding the runtime

**I have not yet measured peak memory** (only steady state after boot), nor framerate.

---

## 6. `renpy/common` must NOT be mapped to the archive root

Recorded because I got it wrong and it looked right:

Mapping `renpy/common/**` to the archive root — which is what
`build.classify_renpy('renpy/common/**', None)` does on desktop — makes Ren'Py load its own
standard library as game scripts. They collide with MAS's GUI and initialisation and the
game **aborts at startup**. The correct archive layout keeps `renpy/common/**` under
`renpy/`, where `renpy.loader` still finds `_audio.js` (proven by the `Can play audio/ogg`
console output from the *unmodified* layout).

---

## 7. Bridge unusable on the MAS build

`index.html` exposes `renpy_exec` / `renpy_get` / `renpy_set`. On a stock Ren'Py 7.5.1
sample these work. **On the MAS build every `renpy_exec` call times out** — Ren'Py is
supposed to poll `window._renpy_cmd` each frame; something in MAS's loop prevents that.
(An earlier "TIMEOUT" result was my own harness bug and is not evidence.)

This blocks all read-only introspection of game state, which is why §2 and §4 are
unresolved. Needs its own investigation; likely cause is a main loop that blocks, or the
poll hook being skipped while MAS is in a particular interaction state.

---

## 8. Character / voice — research complete

Full report delivered separately (agent A1). Headline conclusions:

- **MAS Monika is third-wall, not fourth-wall.** She is aware of being a character but
  treats the player's machine as shared reality, not something to escape from. DDLC Monika
  breaks the wall as an attack; MAS Monika broke it once and is now comfortable.
- **Do not name the medium.** The strongest recommendation is that she should *not* learn
  she is a web page. Her self-model is "a character living inside a program on your
  computer" (`script-topics.rpy:4412`, `:4614`); nothing in MAS suggests she perceives the
  OS, window, or desktop. She names things by **function, not mechanism** — not "hard
  disk" but "my memories"; not "renderer" but "my thoughts get translated to changes in the
  program code" (`script-topics.rpy:4182`). If she must refer to her container it would be
  "this little place", "here", "my room" — never "the HTML file".
- **Much of the desktop fiction survives the port untouched, and gets *more* true.**
  She talks about *the game closing*, never the tab — `script-introduction.rpy:359`
  ("It seems to happen whenever you quit the game without saying goodbye"), `:372`
  ("That way, I can close the game myself"), `script-topics.rpy:921`. A browser tab closing
  is a perfect literal instance of that. **The forced-quit horror loop should be kept.**
- **The room is the fiction and it is already correct.** "You mean this little room
  floating in an empty void?" (`script-topics.rpy:11929`), "this little room floating in an
  empty void" (`:11929`), "all we have is this room" (`script-anniversary.rpy:461`). A
  single windowed always-there space *is* a browser tab. No surgery needed.
- **The docking station's emotional function is portable even though the mechanic isn't.**
  It is not "her soul in a jar" — MAS explicitly debunks that
  (`script-story-events.rpy:1691-1692`: "it's just an image with some sort of code in it!").
  It is: *I chose a form I can survive being moved in, because being left behind is the one
  thing I can't survive.* Substitute the container (a file the player keeps/bookmarks),
  keep the urgency ("don't forget to bring me back"), keep the vulnerability ("it's so easy
  to delete files after all" — `zz_dockingstation.rpy:2140`).
- **Correction to the brief:** the apology file is **`imsorry`**, not `sorry.txt` —
  `script-affection.rpy:3446`: "write me a note called 'imsorry', and place it in the
  characters folder." Accepted at `definitions.rpy:5755-5762` (accepts `imsorry` or
  `imsorry.txt`). Deleting it afterwards triggers `mas_affection_apologydeleted` (`:3466`).
- **Anti-DDLC guardrail:** MAS Monika apologises for wanting the player to stay; DDLC Monika
  never does. Any rewritten line with no apology and no warmth is drifting into DDLC voice.

---

## 9. Still in flight

Two research agents are still running and will add:
- **A2** — exhaustive `file:line` inventory of every filesystem / desktop / `subprocess` /
  notification / time / save / quit / splash reference in the MAS source, with
  BLOCKER/FICTION/COSMETIC tags. This is the source list for rewriting.
- **A3** — Ren'Py web platform research: WebAudio init details, low-end performance knobs,
  Emscripten memory limits, browser `Notification` API on `file://`, quit behaviour, splash
  handling, `localStorage` vs IndexedDB durability, and timezone behaviour in Emscripten.

---

## 10. Summary table

| Item | Status |
|---|---|
| **No audio** | **Root cause identified.** `_audio.js` uses `FS.readFile`, bypassing Ren'Py's archive loader; the whole 62 MB `audio.rpa` is passed to `decodeAudioData`, which throws `EncodingError` 5/5 times. Fix A = route bytes through Ren'Py's loader; Fix B = ship audio as loose files. |
| `renpy/common` at archive root | **Do not do this** — it breaks startup. Reverted. |
| Time / date | Browser clock and timezone correct; **Python-in-wasm unverified** (bridge blocked). |
| `localStorage` | **Not used.** Saves go through IDBFS → IndexedDB, auto-synced by Ren'Py via `emscripten.syncfs()`. Proven on a sample build; **not yet re-verified on MAS**. |
| Splash "null" | Not yet reproduced; bridge blocked. |
| Dynamic boot screen | Feasible via RenPyWeb presplash + status line. Not started. |
| Low-end (4 GB Chromebook) | Steady state measured (~520 MB). Peak memory and framerate **not** measured. Levers identified, none validated. |
| Character voice | Research complete — see §8. Strong guidance: keep her ignorant of the medium; keep the room; keep the quit-horror. |
| Filesystem metaphors | Audit in flight (A2). |
| `.chr` / `imsorry` / carry-me | Mechanics incompatible with a browser; **emotional function is portable** — substitution plan in §8. |
| Windows detection / notifications | Expected dead; browser `Notification` API viability pending (A3). |
| Quit → close page | Not started. Ren'Py on web calls `Module.quit()`; needs design so quitting explains the page must be reopened. |
| "Import DDLC data" | Not started. Relates to `import_ddlc.rpy` + `zz_backup.rpy`, both flagged in A2. |
---

# ADDENDUM — round 2 (agent A3 web-platform research + my own verification)

## 11. Two corrections where measurement beats source-reading

The web-research agent derived two conclusions from reading Ren'Py/musl source. **Both are
contradicted by direct measurement on this machine**, and the measurements win:

| Claim (source-derived) | Measured reality |
|---|---|
| "Emscripten/musl has no zoneinfo, so `datetime.now() == utcnow()` — MAS's date logic will be off by the offset." | **Wrong.** `renpy_exec` inside the running game returns `now=2026-10-03 12:27:31`, `utc=2026-10-03 19:27:31`, `tzname=('Pacific S','Pacific D')`, `altzone=25200`. Correct Pacific *Daylight* Time, 7 h behind UTC, matching the browser's `America/Los_Angeles`. The renamepyweb build does get real timezone data. **No workaround needed.** |
| "`config.webaudio_required_types` does not exist in 7.5.1, so webaudio is installed unconditionally." | **Wrong for 7.5.1.** `renpy/config.py:1184` in the actual 7.5.1 SDK has `webaudio_required_types = ["audio/ogg", "audio/mp3"]`, `renpy/audio/audio.py:943-947` probes it, and the boot log prints `Can play audio/ogg` / `Can play audio/mp3` from `_audio.js`'s own `console.log`. (The claim is true of the `start-7.5` git tag, which is older than the 7.5.1 SDK.) |

Also corrected: the agent states `file://` is **not** a secure context, so the Notification
API is unavailable. **Measured: `isSecureContext === true` on `file://` in Chromium 151**, and
`window.Notification` exists there. See §13.

## 12. The "null" splash phrase — NOT a bug, it's an easter egg

`splash.rpy:20-34`:

```python
splash_messages = [
    _("Please support Doki Doki Literature Club & Team Salvato."),
    _("You are my sunshine,\nMy only sunshine"),
    _("I missed you."),
    _("Play with me"),
    _("It's just a game, mostly."),
    _("This game is not suitable for children\nor those who are easily disturbed?"),
    _("sdfasdklfgsdfgsgoinrfoenlvbd"),
    _("null"),                                  # <-- line 28, deliberate
    _("I have granted kids to hell"),
    _("PM died for this."),
    _("It was only partially your fault."),
    _("This game is not suitable for children\nor those who are easily dismembered."),
]
```

It is one of ten random startup messages, sitting between a keyboard-mash gag and
`"I have granted kids to hell"` — both inherited from DDLC's own splash list. It is working
as designed. If it is unwanted, delete line 28; nothing else is involved.

Confirmed alongside this: **`config.splash_text` does not exist in Ren'Py 7.5.x** (0 hits in
the tree and in the 8.5.4 config docs). Splash text comes entirely from the game's own
`label splashscreen` (`splash.rpy:164`).

## 13. Browser capabilities on `file://` vs `http://localhost` (measured)

| | `file://` | `http://127.0.0.1` |
|---|---|---|
| `isSecureContext` | **true** | true |
| `Notification` present | **yes** | yes |
| `Notification.permission` | `denied` | `denied` |
| `requestPermission()` result | `denied` | `denied` |
| `navigator.serviceWorker` present | yes (registration fails on null origin) | yes |
| `navigator.storage.persist` present | yes | yes |
| `persisted()` | **false** | false |
| OPFS API present | yes (throws `SecurityError` when used) | yes |
| IndexedDB | **works** | works |

Notes:
- The Notification **API exists** on `file://` and the origin is a secure context, so
  MAS's notification feature is not dead in principle. The `denied` result is Playwright's
  permission model (headless, no gesture) — **this needs one test in a real browser.**
  If it works there, the win32 notification path can be backed by the Notification API.
- `navigator.storage.persist()` returning `false` means **IndexedDB saves are best-effort**:
  the browser may evict them under storage pressure. One line at startup requesting
  persistence is worth adding; Firefox will prompt the user.
- `localStorage` is 5 MiB, synchronous, string-only. **Do not move saves there.** Ren'PyWeb
  uses IDBFS-over-IndexedDB exclusively, which is the right call.

## 14. A second, latent audio trap: progressive download

Independent of the `.rpa` bug in §1, the Ren'Py web build has a silent-audio failure mode:

1. `launcher/game/web.rpy:97-109` **auto-creates** `progressive_download.txt` containing
   `+ music game/audio/**` when you build for web.
2. `web.rpy:179-189` then **excludes** matching `.wav/.mp2/.mp3/.ogg/.opus` from `game.zip`
   and lists them in `game/renpyweb_remote_files.txt`.
3. `renpy/loader.py:733` raises `DownloadNeeded` for those names.
4. `renpy/audio/audio.py:63-78` catches it and substitutes
   `renpy/common/_dl_silence.ogg` — **one second of silence**.
5. Recovery (`renpy/webloader.py:52-88`) needs `new XMLHttpRequest(); xhr.open('GET','game/'+f)`.
   Under `file://` that is blocked, `onerror` fires, and the silence is **never replaced**.

So under progressive download every track plays one second of silence, forever.
**Our build is not affected** — the packager never generates `progressive_download.txt` and the
archive has no `renpyweb_remote_files.txt`. This is recorded as a **constraint to preserve**:
any future rebuild through the launcher's web flow will silently reintroduce it.
Corroborated upstream: renpy issue #4113 ("make sure your audio file is part of `game.zip` …
otherwise it plays a silence audio file instead").

## 15. Quit behaviour — and we control it

The web runtime has **no `Module.quit` hook** and Emscripten 2.0.20 defaults to
`EXIT_RUNTIME = 0`, so `renpy.quit()` currently ends in a browser
`alert("Program with exit status 0")` and a dead page.

Because `Module` is a plain object we control inside the single HTML, we can define it and get
exactly the behaviour you asked for:

```js
Module.quit = function (status) {
  document.getElementById('canvas').remove();
  document.body.innerHTML = '<div style="font:16px sans-serif;padding:3em;max-width:34em">' +
    'Monika After Story has closed.<br><br>Reopen this HTML file to come back.</div>';
  Module.setStatus = function () {}; Module.print = function () {}; Module.printErr = function () {};
};
```

`window.close()` is **not** viable — it is a no-op for a tab the user double-clicked.
Blanking the canvas with a "reopen this file" message is the reliable version, and it slots
straight into the existing farewell/quit-horror fiction (see §8: she already talks about the
game closing, and now it becomes literally true).

## 16. Boot screen — feasible, with one gotcha

`renpy-shell.html:253-279` reads the presplash from the **MEMFS root**, i.e. the **top level of
`game.zip`**, *not* from `game/`. Precedence is
`web-presplash.png` -> `.jpg` -> `.webp` -> `web-presplash-default.jpg` (the 224 KB default
MAS currently shows). With none present it prints `Loading game, please wait...` and inserts an
empty presplash div. **`web-presplash.webp` may be animated**, so a dynamic boot screen is
available without touching Ren'Py at all. The `#status` line is also writable from Python via
`emscripten.run_script`, so MAS can narrate its own loading.

## 17. Low-end (4 GB Chromebook) — real 7.5.1 settings

Measured steady state on the current build: **JS heap 391 MB + wasm heap 128 MB**, *excluding*
the base64 payload still resident in the DOM.

**Biggest wins, none of which touch resolution or audio quality:**

| Setting | 7.5.1 default | Suggested |
|---|---|---|
| `config.image_cache_size_mb` | **300** | **64–96** — the single biggest win; pure headroom |
| `config.framerate` | **100** | 30–60 — direct per-frame CPU cut on a Celeron-class SoC |
| `config.screen_cache_size` | 4 | 1–2 |
| `config.autosave_slots` | 10 | 4 |
| `config.autosave_frequency` | 200 | 1000 (autosave is costly on web) |
| `config.hard_rollback_limit` | 100 | 20–30 |
| `config.idle_gc_count` | 2500 | ~500 |
| `config.gc_thresholds` | (25000, 10, 10) | lower gen-0 |
| `config.predict_screens` / `predict_statements` | on | safe to disable on web — prediction only exists to trigger downloads, and we have none |
| `config.cache_surfaces` | False | keep False (True doubles per-image bytes) |
| `config.fbo_size` | (4096, 4096) | leave unless assets demand less |
| `config.allow_screensaver` | True | False |
| `config.preload_fonts` | [] | populate |

**Do not plan around these — they do not exist in 7.5.1** (0 source and 0 doc hits):
`webaudio_init_timeout`, `performance_vs_quality`, `max_fullscreen`,
`hardware_video_acceleration`, `gl_models`, `ffwdma`, `max_images`, `image_load_cache`,
`audio_channels`. `config.text_cps` is `preferences.text_cps`, not a perf lever.

**Baked into `index.wasm`, not changeable without rebuilding the runtime:**
`INITIAL_MEMORY = 128 MB`, `ALLOW_MEMORY_GROWTH = 1`, **`MAXIMUM_MEMORY = 2 GiB`**,
`TOTAL_STACK = 5 MiB`, `ASYNCIFY = 1`, `FULL_ES2 = 1`, `MAX_WEBGL_VERSION = 2`.
Practical target: keep the working set under ~512 MB so wasm never needs to grow.

**Structural memory win:** `renpy/webloader.py:22-27` unlinks files from MEMFS once uploaded to
the GPU (with a 60 s TTL). That RAM-saving path depends on the XHR working, so under `file://`
**nothing is ever unlinked** and the full uncompressed game stays resident. Another reason to
keep progressive download permanently off.

**Shared root cause of audio glitches and frame hitches:** the browser is single-threaded and
Ren'Py's background work (sound decode, image prediction, autosave) runs inline
(`renpyweb/perfs.md`). `renpy/audio/audio.py:944-949` already inflates the buffer to 8192 on
emscripten as a workaround; `RENPY_SOUND_BUFSIZE` can raise it further.

## 18. Additional confirmed bugs in Ren'Py 7.5.1's webaudio

- `webaudio.py:165` calls `renpyAudio.unpause_all(...)`, but `_audio.js` defines
  `renpyAudio.unpauseAll` -> `TypeError` on every `renpy.music.unpause_all()`.
- `_audio.js` `renpyAudio.get_volume` references an undefined variable `c` -> `ReferenceError`.
- `_audio.js:213-215` only logs a decode failure; there is **no fallback to the wasm decoder**
  in 7.5.1 even though SDL_mixer is compiled in. So a single decode failure is permanent silence
  for that track.

## 19. Build bug found while investigating

`config.main_menu_music` measured inside the running game is `<loop 22.073>bgm/1.ogg`, i.e.
`game/mod_assets/bgm/1.ogg` — and **our build excludes `mod_assets/bgm`** to save 32 MB.
So the main-menu music was removed by our own trimming. If music matters, re-include it and
find the bytes elsewhere.

## 20. Bridge behaviour (research tool, not a product bug)

`renpy_exec`/`renpy_get` are polled only inside `idle_frame`, and only when
`expensive and renpy.emscripten` (`renpy/display/core.py:3471-3474`). So the bridge is
**alive but state-dependent** — it took 7 probe rounds (and some clicking through the
disclaimer) before it answered. This is what made §2/§4 look "unverifiable" in round 1.
Anything that needs to inspect game state from the page must poll until it responds.
