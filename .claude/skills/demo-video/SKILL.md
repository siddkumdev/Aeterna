---
name: demo-video
description: Make or re-cut Aeterna's demo/trailer video - the VR player bot records real gameplay footage in Godot, a storyboard (cut_spec.json) anchored to game events picks the clips, and Remotion edits in the score, title, captions and transitions. Use when asked to make, re-record, re-cut, re-time or re-render the demo video, a trailer, or a short gameplay clip.
---

# demo-video

The pipeline lives in `video/` (details: `video/README.md`). Three stages: **record** (bot plays the real game) -> **cut** (storyboard -> clips) -> **edit** (Remotion). Everything in it is the game's own footage, music, fonts and palette; the title, caption and transition styles are adapted from video-shotcraft (Apache-2.0, credited in the README). Keep that credit if you reuse them.

## 0. Ask first
What the video is for and its length limit (the hackathon demo: under 3 minutes). Is it a new take (new footage), a re-cut (same footage, different clips or captions), or only a re-render? Is the music on? Captions and story beats are the user's call: propose them, don't decide them.

## 1. Record the footage (new take only)
The bot (`godot/tools/vr_play.gd`, mode `showcase`, `do_showcase()`) plays a full run at 1x like a player who knows the game, driving the real VR camera and hands from a headset recording. Its camera is steadied (no recorded jitter, slow head turns).
1. Add a temporary `godot/override.cfg` that sets the viewport to 1920x1080. **Delete it afterwards**: it would otherwise change every later run and build.
2. Record with the music off (the edit lays the score under continuously), absolute paths:
   ```
   VRH_NOMUSIC=1 "<GODOT_EXE>" --xr-mode off --write-movie <out>/run.avi --fixed-fps 30 --path godot -s res://tools/vr_play.gd -- <recording.bin.gz> <out> showcase
   ```
   `<GODOT_EXE>` is in `local.env`; the newest recording is in `quest_data/recordings/`. The run also writes `<out>/events.txt` (game events with times), which the storyboard uses.
3. `ffmpeg -i <out>/run.avi -c:v libx264 -crf 18 -c:a aac <out>/raw.mp4`, then copy to `video/public/footage/raw.mp4` (git-ignored, like all of `video/public/` and `video/out/`).
4. Look at a few frames before going on: the framing, the HUD, nothing stuck.

## 2. Cut
- Storyboard: `video/cut_spec.json`. Each section is a list of clips `{at: <event>, off: <seconds from it>, len: <seconds>, caption?: {kicker, line, accent}}`. Clips are anchored to events, not timestamps, so the same edit fits any take of the showcase run.
- First time on a machine: `cd video && npm install && python copy_assets.py` (copies the game's fonts and music into `public/`).
- `python video/make_cuts.py <out>` cuts the clips and writes `video/src/cuts.json`.
- Keep its ffmpeg settings: **all-intra clips with zero-based timestamps** (`-g 1 -bf 0`, `setpts=N/30/TB`, `asetpts=PTS-STARTPTS`, `-avoid_negative_ts make_zero`). With normal keyframes the render stuttered, because Remotion could not land on exact frames (fixed in 898b1ae). Game sound is boosted (`volume=3.0` with a limiter) so it reads under the music.

## 3. Edit and render
- Composition: `video/src/Demo.tsx` (sequence), `shots.tsx` (title, captions, flash cuts, outro), `theme.ts` (palette and fonts), `lib/ease.ts`.
- Preview: `cd video && npm run studio`.
- Render: `npx remotion render src/index.ts AeternaDemo out/aeterna_demo.mp4` (and `AeternaDemoNoMusic` for the version without the score).
- Watch the render yourself before showing it: the length is under the limit, the captions are readable, and audio and video stay in sync. Run the **player-critic** on stills from it.

## 4. Report and log
Send stills or the file (SendUserFile), then: the length, what changed, the take used, and anything rough. Commit and push the spec, code and tool changes (skill `github-sync`); not the footage or the renders (git-ignored; the `.mp4` that is meant to be kept goes through LFS only if the user asks).
