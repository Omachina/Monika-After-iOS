# Web Edition Session Handoff

## Scope and result

This workspace contains an active Ren'Py-to-web port with prior mobile layout,
performance, audio, persistence, and browser compatibility work. This continuation
adapted additional dialogue for web and phone use, fixed a pre-existing dangling
conditional that blocked compilation, recompiled the project, and refreshed the
active `build/masproject/web-folder`. Preserve the existing modified and untracked
workspace files; do not reset the tree to a clean git state.

## Gameplay changes

- `build/masproject/game/script-affection.rpy`: apology is handled in the web
  dialogue using typed input instead of looking for `characters/imsorry`. Accepted
  apologies clear the pending state; declining or entering unrelated text retains
  it so the player can try again. Desktop file-based behavior is preserved.
- `build/masproject/game/script-holidays.rpy`: the birthday hint is delivered as
  dialogue on web, with a yes/no choice persisted as the party confirmation. The
  web check no longer requires `characters/oki doki`; desktop note and file behavior
  remains intact. The web birthday follow-up also refers to browser site storage
  rather than asking the player to back up a file.
- `build/masproject/game/zz_consumables.rpy`: the shopping-list file is written only
  on desktop. Web callers show the low-consumable list in dialogue instead.
- `build/masproject/game/zz_dockingstation.rpy`: first-time departure dialogue now
  explains that Monika cannot be moved out of the browser and no folder operation is
  needed.
- `build/masproject/game/zz_backup.rpy`: web players are told to screenshot or
  write down the recovery steps while they are visible; `recovery.txt` is only
  created on desktop.
- `build/masproject/game/zzz_webedition.rpy`: removed the duplicate apology label
  override after the original affection labels gained the web-aware flow. This
  leaves one source of truth and avoids label-order ambiguity.
- `build/masproject/game/script-introduction.rpy`: web bookmark and topic-skip
  instructions explain that the `b`/`x` shortcuts need a keyboard and are unavailable
  on touch-only devices.
- `build/masproject/game/script-story-events.rpy`: web shortcut copy is explicit;
  the browser notification fallback no longer suggests installing `notify-send`;
  crash and recovery dialogue uses browser/device wording and avoids filesystem
  backup directions for web storage. Corruption recovery has a browser-specific
  dialogue path.
- `build/masproject/game/script-topics.rpy`: adapted screen-care advice and its
  menu title for screens/phones; made battery and prom dialogue browser-aware; and
  clarified privacy, control, power-surge, cursor/tap, and browser-game references.
  The prom line no longer tells web players to bring a character file.
- `build/masproject/game/script-brbs.rpy`: nested the web nap line in its intended
  normal-affection branch. The prior indentation left `elif` statements dangling
  and stopped Ren'Py compilation.

No export or file-transfer behavior was added. Desktop branches retain their
filesystem dialogue where it applies.

## Mobile presentation and runtime

- `build/masproject/game/00webedition.rpy`: mobile render size is capped at
  1152x648 (16:9), approximately 19% fewer rendered pixels than 1280x720. Existing
  mobile runtime settings include 30 FPS, a 16-image cache, a 64 MiB image cache,
  one cached screen, and reduced rollback/prediction work.
- `build/web_mobile.py`: the page uses a centered 16:9 game canvas on a black
  background, so unused space becomes black side/top bars rather than a stretched
  game. Loader/progress layers are kept above the canvas and styled for visibility.
  An empty data favicon avoids the unnecessary favicon 404.
- `build/masproject/game/00webedition.rpy`: the browser-console `KeyError` in
  `mas_web_notify` came from Python `.format()` interpreting JavaScript braces as
  format fields. The helper now assembles the JavaScript using JSON-encoded values
  and concatenation, so literal JS braces are not parsed as Python placeholders.

## Build and verification

- Compiled the current `build/masproject` sources with the local Ren'Py 7.5.1 SDK.
  Compilation succeeded after the `script-brbs.rpy` indentation fix. Ren'Py printed
  existing `SyntaxWarning`s and a missing `wmic` message, but exited successfully.
- Rebuilt the full-content web package with `build/webpack.py`, staged it, then
  copied the staged output files into `build/masproject/web-folder`. The temporary
  staging folder was removed after installation.
- Active `game.zip`: 402,367,915 bytes, SHA-256
  `0b02f232d56d570f8b64f789ff9d8846d1713e186cb14dc0b17e45a4253bdf06`.
  `index.html` uses `game.zip?v=0b02f232d56d570f`, matching the archive hash.
- The archive contains 1,701 entries. The packaged bytecode for `script-topics`,
  `script-story-events`, `script-introduction`, `script-holidays`, and `script-brbs`
  matches the corresponding compiled project `.rpyc` files.
- The current build also includes the corrected `renpy/common/_audio.js` source in
  `game.zip`; the archive was inspected to confirm the `end - start` duration fix is
  present. Project compilation completed successfully with the same pre-existing
  SyntaxWarnings and `wmic` message.
- The game was not launched in a browser after this rebuild. No runtime verification
  of the new dialogue paths was performed.

## Browser checks and known limits

- Browser console output was inspected. The actionable notification `KeyError` was
  fixed. The favicon 404 was addressed. The pasted log's extraction completed in
  about 3.1 seconds; the libpng iCCP profile warning is non-fatal. `SyntaxWarning`
  and occasional overlapping `FS.syncfs` warnings were also observed and were not
  established as blockers.
- A packaged Ogg track decoded and started through Web Audio (231 seconds,
  48 kHz, stereo; playback clock advanced). This verifies that Ogg audio can play
  in the browser, but **does not verify selecting a track in the in-game music
  menu**. Reaching the menu would require accepting the game's consent screen;
  that action was not taken. Runtime verification of the dialogue paths is likewise
  still outstanding.
- No on-device iPhone 14 Pro Max benchmark was performed. iOS Ogg support varies by
  version: Safari gained full Ogg Vorbis support in iOS 18.4; earlier versions may
  have partial or no support. See [Can I use: Ogg Vorbis](https://caniuse.com/ogg-vorbis)
  and [MDN: decodeAudioData](https://developer.mozilla.org/en-US/docs/Web/API/BaseAudioContext/decodeAudioData).

## Dialogue review status and follow-up

- Inventory: 17,690 utterance statements across 40 `.rpy` files. Prior file-level
  reviews are recorded in `build/research/dialogue-review-status.md`.
- `script-topics.rpy` had 8,311 utterance rows traversed in source order. Adult-topic
  passages and song lyrics were deliberately omitted, so this is not a complete
  literal word-for-word read of that file.
- Touch-only users still cannot use the bookmark (`b`) or topic-skip (`x`) shortcuts;
  the dialogue now says so. Adding touch controls requires a separate UI/input change.
- The browser corruption-recovery dialogue avoids filesystem backup directions,
  but the underlying recovery setup still reads and writes filesystem backup notes.
  Check whether that path can run in the web runtime before treating browser recovery
  as reliable. Do not add export behavior.

## Further performance options

- If 1152x648 is still too demanding, 960x540 keeps 16:9 and reduces rendered pixels
  by about 31% from the current cap, at the cost of some sharpness.
- The current full-content archive is roughly 384 MiB. `build/webpack.py` has an
  optional `--mobile` asset-reduced mode that can substantially reduce download and
  startup memory, but it removes or limits assets/content (including much of the
  music/audio and non-room visuals). Do not switch the shipped build to that mode
  without choosing the desired content tradeoff.
- Lowering frame rate below 30 FPS is another possible tradeoff, but may make
  animation noticeably less smooth; measure on-device before changing it.

## Audio and update follow-up

- The game source disables `synchro_start` for MAS music on web. This avoids a
  transition path where the Ren'Py 7.5.1 WebAudio channel remains paused after the
  main menu. The engine patch also clears the channel's paused flag in `unpause`
  and `unpauseAllAtStart`, and fixes the `get_volume` accessor. These fixes are
  present in the rebuilt archive. Browser playback of the actual spaceroom flow
  still needs an in-game check.
- MAS's music helper defaults to `loop=True`; Ren'Py's Python channel code requeues
  looped tracks on web. `build/patch_engine.py` also fixes the Web Audio bridge's
  end-time argument: Ren'Py supplies an absolute end position, but
  `AudioBufferSourceNode.start()` expects a duration. The duration is now computed as
  `end - start`, which fixes the loop boundary for tracks with `<loop N to M>` specs.
  The in-game loop behavior is still unverified because the consent screen was not
  accepted during prior browser checks.
- Browser audio decode already uses Web Audio `decodeAudioData()`. There is no
  portable Ren'Py switch to force hardware audio decoding. WebCodecs exposes
  hardware-accelerated decoding but requires low-level encoded-chunk management, so
  it is not a drop-in improvement for this channel-based Ren'Py backend. The current
  mobile render/cache limits remain the measured-safe performance knobs; no further
  device-specific reductions were made without an iPhone profiling run.
- `audio.rpa` is intentionally absent. `build/webpack.py` expands its supported
  audio files into loose files because Ren'Py 7.5.1's web backend reads audio from
  the virtual filesystem and cannot decode audio nested in an RPA archive.
- MAS's normal updater is disabled on web because it installs files over the
  running game. Web releases should be rebuilt from the updated MAS sources and
  deployed as a web-folder update; players reload the page to start the new build.
  The host should revalidate `index.html` (the generated Apache config already
  sets `max-age=0`) so it discovers the changed archive URL. Ren'Py's built-in
  updater is documented for desktop platforms, not web builds.
