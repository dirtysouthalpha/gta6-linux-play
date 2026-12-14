# GTA VI on Linux (victory-linux) — NUKE setup notes

Instructions only. **No game files, no keys, no private network details in this repo.**
You must own the game and rip your own copy. This documents how the machine is set up to run it via [victory-linux](https://github.com/darkrp/victory-linux) (GPL) under Wine/Proton.

## Result so far
- Boots to title, 30 fps, gamepad menus work.
- World load: pack streaming (levels.rpf) runs at >1 GB/s, but the game has not yet reached in-game state in testing; treat the world-load step as **experimental**.

## Hardware / software
- GPU: AMD Radeon 8060S (RADV, `VK_DRIVER_FILES=/usr/share/vulkan/icd.d/radeon_icd.json`)
- Runtime: X11/Xwayland (`DISPLAY=:0`, Xwayland auth file under `/run/user/1000`), NOT the wayland driver
- Wine: GE-Proton11-18 with a custom `wineserver` (see below)
- Emulation layer: `victory-linux` built from source (`cargo build --release`), exe path via `VICTORY_EXE`

## Building the wineserver (view-tree patch)
Stock wineserver walks a linked list per view; the view-tree commit (upstream wine `3217449b`, "server: Store per-process memory views in an rbtree") makes lookups O(log n):

```bash
git clone --branch GE-Proton11-18 <GE-Proton repo>   # submodules: wine-staging dxvk vkd3d-proton d7vk openvr dxvk-nvapi
cd ge && git submodule update --init --depth 1 wine-staging dxvk vkd3d-proton d7vk openvr dxvk-nvapi
cd wine && git remote add up https://gitlab.winehq.org/wine/wine.git
git fetch --depth 300 up master
bash ../patches/protonprep-valve-staging.sh          # from the ge root, exit 0, no FAILED
git show 3217449b | patch -p1                        # replaces two generate_dll_event calls with generate_debug_event if the tree predates them
autoreconf -fi && tools/make_requests && tools/make_specfiles
mkdir build && cd build
../configure --enable-win64 --without-x --without-freetype ... (all --without-*)
make -j$(nproc) server/wineserver
```

Then copy the GE-Proton dir, drop the built `server/wineserver` into `files/bin/wineserver`, and point `VICTORY_PROTON`/`VICTORY_WINESERVER` at that copy. If you see `wineboot c000000d` or an fsync assertion: `pkill -f wineserver; rm -rf /tmp/.wine-$UID` and relaunch (stale socket/shm state).

## Launcher
`~/bin/gta-play` pauses GPU-holding services (a local LLM lane on the same GPU), runs the game, and restores them on exit via an EXIT trap. It never touches DNS, the LLM API proxy, or the network tunnel services this box also runs.

## Game log / debugging
- Log: `~/.local/share/victory-linux/logs/<ts>.log` — `grep "fps," | tail -1` shows `N draws` per frame; menu states have stable draw counts (title 21, loading 6, menus 22–39).
- World-load progress: `grep -c "dstorage: file opened"` (~68 packs at world load), and `/proc/<pid>/fdinfo` positions on `pack/*.rpf` for streaming rate.
