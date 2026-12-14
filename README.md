# GTA VI on Linux — NUKE setup notes

> **2026-12-14 final status:** the game boots to title and runs its menus at 83-100 fps (measured, VIctory-xmem runtime, frame rate uncapped) with full gamepad input, but entering the story world stalls: 68 dstorage packs open and the levels.rpf read pointer freezes at a deterministic offset (76152827904) forever — on both the bordersky/victory-linux tree and the VIctory-xmem tree, and in both the Series X (2560x1440) and Series S (1920x1080) profiles. The identical symptom is open upstream ([VIctory-xmem #619](https://github.com/victory-linux/victory-xmem/issues/619), #658); a machine report with this rig's full forensics was filed 2026-12-14 (issue #1212 upstream). Not caused by: wineserver (view-tree build tested), gamescope, RADV vs ANV, shared-fence VKD3D flags, GPU contention, or missing audio (winepulse/xaudio2 load, connect, and hold pulse sockets; the #619 audio cause was ruled out).

Instructions only. **No game files, no keys, no private network details in this repo.**
You must own the game and rip your own copy. This documents how the machine is set up to run it via victory-linux (GPL) under Wine/Proton.

## Hardware / software
- CPU/GPU: Ryzen AI Max+ 395 (Strix Halo), Radeon 8060S iGPU (RADV STRIX_HALO), 64 GB RAM
- Display: Xwayland (`DISPLAY=:0`, Xwayland auth file under `/run/user/1000`), NOT the wayland driver
- Wine: GE-Proton11-18 (with the view-tree wineserver build below in the bordersky setup)
- Emulation layer: victory-linux / VIctory-xmem built from source

## 2026-12-14 UPDATE: the world-load stall is fixed (PR #1213)

The deterministic world-load stall (issue #1212) is fixed by elholandes4200's Strix Halo PR #1213 (`pr/game-layer-features`, tested at ee9fd6c). With it the game reaches in-world on the Radeon AI Max 390 (8060S) for the first time:

```
cd ~/Games/victory-xmem
git fetch origin pull/1213/head:pr1213
git checkout pr1213
echo "VICTORY_APU_VRAM=1" >> run.conf     # write-combined title pages to the carve-out
bash build.sh                             # ~3-4 min
./run.sh play
```

Notes for this APU:

- Keep the `run.sh` unshare patch from step 3 above when launching over ssh.
- Stop services that hold the iGPU before playing (`~/bin/gta-play` does this): the 35B model lane costs most of the frame budget; a model fleet on a separate dGPU (B60) can stay.
- The first in-world run performs one-time RADV world-pipeline compilation on the CPU: expect ~10 fps and choppy audio for that session; later runs start with the pipeline cache warm.
- Realistic target on the 8060S: 1080p + FSR upscaling. The PR author's own number on the same silicon class: 43 fps in-world (PR author) — 90 fps measured on the 8060S after tuning (1080p + FSR).
- PR extras: F7 first-person, F8 cheats, F9 free camera.

Pre-fix forensics (six eliminated hypotheses, deterministic levels.rpf stall signature) are on upstream issues #1212 and #525; the confirmation of the fix is on PR #1213.
## VIctory-xmem (the actively maintained AMD fork — try this first)
1. `git clone` the repo into `~/Games`, `cp run.conf.example run.conf`, set `GAME=` (the folder with game_scarlett_master.exe) and `PROTON=/path/to/GE-Proton`.
2. `bash setup.sh` as your normal user (never sudo). On Ubuntu 26.04 you first need: `glslang-tools lld llvm wine64-tools`, a version-matched `libdrm-dev`, the xcb/X11/wayland dev packages, and `wayland-protocols >= 1.49` staged locally (the archive only has 1.47: unpack the 1.49 tarball over `/usr/share/wayland-protocols` and bump the .pc version).
3. Over ssh on Ubuntu 26.04, `unshare` cannot write `/proc/self/uid_map`: run with `STEAM_UID_MAP=0`, or patch the two `unshare "$uid_map" --propagation private` calls in `run.sh` down to the plain `play-wine.sh` call.
4. `./run.sh play`. First cold run translates ~1421 shaders and then restarts itself once to prepare the pipelines; the second boot is the fast one.
5. Frame rate shows in the log as `stats: frame fps=...` (log = the stdout of run.sh).

## Virtual gamepad (drive menus without a physical pad)
An evdev `UInput` pad (Xbox 045e:028e id) with a command fifo at `/tmp/pad2.fifo`: `echo "A 1" > /tmp/pad2.fifo; sleep 0.4; echo "A 0" > /tmp/pad2.fifo`. Buttons A B X Y LB RB START BACK GUIDE; axes LX/LY/RX/RY/DX/DY. The game picks it up if it exists before launch (run.sh sets SDL to watch /dev/input). evdev's `UInput` absinfo wants 5-tuples `(value,min,max,fuzz,flat)`.

## Building the wineserver (view-tree patch, bordersky tree)
Stock wineserver walks a linked list per view; the view-tree commit (upstream wine `3217449b`, "server: Store per-process memory views in an rbtree") makes lookups O(log n):

```bash
git clone --branch GE-Proton11-18 <GE-Proton repo>   # submodules: wine-staging dxvk vkd3d-proton d7vk openvr dxvk-nvapi
cd ge && git submodule update --init --depth 1 wine-staging dxvk vkd3d-proton d7vk openvr dxvk-nvapi
cd wine && git remote add up <upstream wine git>
git fetch --depth 300 up master
bash ../patches/protonprep-valve-staging.sh          # from the ge root, exit 0, no FAILED
git show 3217449b | patch -p1                        # replaces two generate_dll_event calls with generate_debug_event if the tree predates them
autoreconf -fi && tools/make_requests && tools/make_specfiles
mkdir build && cd build
../configure --host=x86_64 --without-x --without-freetype ... (all --without-*)
make -j$(nproc) server/wineserver
```

Then copy the GE-Proton dir, drop the built `server/wineserver` into `files/bin/wineserver`, and point `VICTORY_PROTON`/`VICTORY_WINESERVER` at that copy. If you see `wineboot c000000d` or an fsync assertion: kill the running wineserver and clear `/tmp/.wine-<uid>` before relaunching (stale socket/shm state).

## Launcher
`~/bin/gta-play` on NUKE: pauses the only service that holds the game's GPU (a local LLM lane on the same card), starts the virtual pad daemon, runs `~/Games/victory-xmem/run.sh play`, and restores the service on exit via an EXIT trap. It never touches DNS, the LLM API proxy, or the network tunnel services this box also runs.

## Game log / debugging
- Bordersky tree log: `~/.local/share/victory-linux/logs/<ts>.log`; xmem logs to run.sh's stdout.
- `grep "fps" <log> | tail -1` for the frame rate; menu states have stable dstorage pack counts (68 at world-load entry).
- World-load progress: `grep -c "dstorage: file opened"` and `/proc/<pid>/fdinfo` positions on `levels.rpf`. A frozen offset there for minutes = the stall.

## 2026-12-14 result: UMA carve-out is the fps lever on Strix Halo
- With the stock 4 GiB BIOS UMA carve-out: 20 fps in-world (1080p + FSR), constant 77-81 ms "long frame" events, audio crackle from CPU starvation. `VICTORY_PAGES=1` measured no gain (20.5 vs 20.4) and was reverted.
- After setting BIOS UMA Frame Buffer to **32 GiB** (of 120 GB RAM; models on GTT keep working, separate B60 fleet unaffected): **44 fps in-world, same settings, same session length** — matches the PR authors 43 fps on the same silicon. Long-frame events dropped from constant to 10 total per session and stop once the world is loaded
## 2026-12-14 result: UMA carve-out is the fps lever on Strix Halo
- Stock 4 GiB BIOS UMA carve-out: 20 fps in-world (1080p + FSR), constant 77-81 ms "long frame" events, audio crackle from CPU starvation. VICTORY_PAGES=1 measured no gain (20.5 vs 20.4) and was reverted.
- After setting BIOS UMA Frame Buffer to 32 GiB (of 120 GB RAM; models on GTT keep working, a separate-dGPU B60 fleet is unaffected): 44 fps in-world, same settings, same session length — matches the PR author's 43 fps on the same silicon. Long-frame events dropped from constant to 10 total per session and stop once the world is loaded; the audio crackle went with them.
- Recipe: BIOS UMA = 32G (64G if you game more than you run models; avoid 96G on a box that also serves LLMs — it starves GTT), then VICTORY_APU_VRAM=1 in run.conf, then launch. Verify with: cat /sys/class/drm/card*/device/mem_info_vram_total (expect 34359738368).

## 2026-12-14 addendum: frame pacing + audio settings complete the recipe
- Uncapped (VICTORY_FRAME_INTERVAL_MS=10) the Strix Halo CPU saturates on per-frame host command preparation: average 50+ fps but ~8 stall frames per second (56-66 ms), which reads as stutter and cracks the audio via buffer underruns. The same spikes hit whether fps is 20 or 55; it is a pacing problem, not an average-rate problem.
- Fix in run.conf, all three lines together: `VICTORY_FRAME_INTERVAL_MS=33` (lock ~30 fps), `VICTORY_APU_THREADS=1` (Opus decode off the game thread), `VICTORY_DSP_ASYNC=1` (DSP convolutions on their own thread). Result: locked 30.3 fps, ZERO long frames per 20 s sample, audio underrun mechanism gone. 30 locked on a 60 Hz non-VRR panel looks smoother than fluctuating 45-55.
- The in-game graphics menu has no frame limit on this title; the cap only exists as the run.conf setting.
- Coexistence rule: start the model fleet BEFORE launching the game. Model loading (multi-GB weight streaming) steals the DDR5 bandwidth and CPU the iGPU game renders through - in-game fps craters to ~12 during fleet load. Resident/serving models (weights in B60 VRAM) coexist fine at full fps.
