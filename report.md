# motiscope analysis report

**Source:** `D:\down\video.mp4`  
**Duration:** 15.02s ﹞ **fps:** 60.0 ﹞ **size:** 1920℅1080 ﹞ **codec:** h264

> 15.02s clip at 60.0fps, 1920x1080. 42 segment(s): move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold, move, hold. Dominant easing: spring. Profile: high visual complexity, moderate motion.

## Motion-energy curve

Per-frame motion magnitude (mean pixel change vs previous frame). This is the source of truth for **timing and easing** 〞 read the shape per segment rather than eyeballing frames.

```
肝肝芒肝肝肘肝肚肝肝肛肝肘肝肝肝肝肝��肝肘肝肘肘肝肝肝肝肝肝肘肝肝肚肝肝肝肝育肝肝肛肝肚肝肝肝肝肝肝
```
peak 118.375 @ 4.5s ﹞ mean 14.175 ﹞ hold threshold 3.276

## Segments (beats)

| # | kind | start | end | dur | easing | cubic-bezier | conf |
|---|------|-------|-----|-----|--------|--------------|------|
| 0 | move | 0.00s | 0.23s | 0.23s | ease-out | `0.0,0.0,0.58,1.0` | measured |
| 1 | hold | 0.25s | 0.50s | 0.25s | 〞 | 〞 | 〞 |
| 2 | move | 0.52s | 0.75s | 0.23s | ease-out | `0.0,0.0,0.58,1.0` | measured |
| 3 | hold | 0.77s | 1.00s | 0.23s | 〞 | 〞 | 〞 |
| 4 | move | 1.02s | 1.20s | 0.18s | ease-out | `0.0,0.0,0.58,1.0` | measured |
| 5 | hold | 1.22s | 1.50s | 0.28s | 〞 | 〞 | 〞 |
| 6 | move | 1.52s | 1.70s | 0.18s | ease-out | `0.0,0.0,0.58,1.0` | measured |
| 7 | hold | 1.72s | 1.95s | 0.23s | 〞 | 〞 | 〞 |
| 8 | move | 1.97s | 2.20s | 0.23s | ease-in-out | `0.42,0.0,0.58,1.0` | measured |
| 9 | hold | 2.22s | 2.47s | 0.25s | 〞 | 〞 | 〞 |
| 10 | move | 2.48s | 2.73s | 0.25s | ease-out | `0.0,0.0,0.58,1.0` | measured |
| 11 | hold | 2.75s | 2.97s | 0.22s | 〞 | 〞 | 〞 |
| 12 | move | 2.98s | 3.23s | 0.25s | ease-out | `0.0,0.0,0.58,1.0` | measured |
| 13 | hold | 3.25s | 3.45s | 0.20s | 〞 | 〞 | 〞 |
| 14 | move | 3.47s | 3.72s | 0.25s | ease-out | `0.0,0.0,0.58,1.0` | estimated |
| 15 | hold | 3.73s | 4.00s | 0.27s | 〞 | 〞 | 〞 |
| 16 | move | 4.02s | 4.23s | 0.22s | ease-out | `0.0,0.0,0.58,1.0` | measured |
| 17 | hold | 4.25s | 4.48s | 0.23s | 〞 | 〞 | 〞 |
| 18 | move | 4.50s | 4.72s | 0.22s | ease-out | `0.16,1.0,0.3,1.0` | estimated |
| 19 | hold | 4.73s | 4.98s | 0.25s | 〞 | 〞 | 〞 |
| 20 | move | 5.00s | 5.22s | 0.22s | ease-out | `0.16,1.0,0.3,1.0` | estimated |
| 21 | hold | 5.23s | 5.48s | 0.25s | 〞 | 〞 | 〞 |
| 22 | move | 5.50s | 5.83s | 0.33s | ease-out | `0.16,1.0,0.3,1.0` | estimated |
| 23 | hold | 5.85s | 5.98s | 0.13s | 〞 | 〞 | 〞 |
| 24 | move | 6.00s | 6.18s | 0.18s | ease-out | `0.0,0.0,0.58,1.0` | measured |
| 25 | hold | 6.20s | 6.48s | 0.28s | 〞 | 〞 | 〞 |
| 26 | move | 6.50s | 7.33s | 0.83s | spring | `0.34,1.56,0.64,1.0` | estimated |
| 27 | hold | 7.35s | 7.48s | 0.13s | 〞 | 〞 | 〞 |
| 28 | move | 7.50s | 7.67s | 0.17s | ease-out | `0.0,0.0,0.58,1.0` | estimated |
| 29 | hold | 7.68s | 7.98s | 0.30s | 〞 | 〞 | 〞 |
| 30 | move | 8.00s | 11.68s | 3.68s | spring | `0.34,1.56,0.64,1.0` | estimated |
| 31 | hold | 11.70s | 12.00s | 0.30s | 〞 | 〞 | 〞 |
| 32 | move | 12.02s | 12.22s | 0.20s | ease-out | `0.0,0.0,0.58,1.0` | estimated |
| 33 | hold | 12.23s | 12.47s | 0.23s | 〞 | 〞 | 〞 |
| 34 | move | 12.48s | 12.77s | 0.28s | ease-in-out | `0.42,0.0,0.58,1.0` | estimated |
| 35 | hold | 12.78s | 12.97s | 0.18s | 〞 | 〞 | 〞 |
| 36 | move | 12.98s | 13.27s | 0.28s | ease-out | `0.0,0.0,0.58,1.0` | estimated |
| 37 | hold | 13.28s | 13.48s | 0.20s | 〞 | 〞 | 〞 |
| 38 | move | 13.50s | 13.63s | 0.13s | ease-out | `0.0,0.0,0.58,1.0` | measured |
| 39 | hold | 13.65s | 13.87s | 0.22s | 〞 | 〞 | 〞 |
| 40 | move | 13.88s | 14.38s | 0.50s | ease-out | `0.0,0.0,0.58,1.0` | estimated |
| 41 | hold | 14.40s | 14.98s | 0.58s | 〞 | 〞 | 〞 |

**Dominant easing:** `spring`

**Content profile (SI/TI):** high visual complexity, moderate motion

**Hard cuts:** 11.517s

**Freezes/holds:** 0.283每0.517s, 0.75每1.017s, 2.217每2.467s, 2.767每2.983s, 3.283每3.467s, 3.75每4.017s, 4.233每4.5s, 4.717每5.0s, 5.25每5.5s, 5.85每6.0s, 6.2每6.4s, 7.717每8.0s, 11.833每12.017s, 12.183每12.483s, 12.783每13.0s, 13.25每13.5s, 13.65每13.883s

## Curated frames

_Auto-decomposed (frames allocated by motion magnitude): frames concentrated on 21 motion beat(s); each hold gets one frame._

- beat 0.00每0.23s (move): 3 frames @ ~12.9fps
- beat 0.52每0.75s (move): 3 frames @ ~12.9fps
- beat 1.02每1.20s (move): 3 frames @ ~16.4fps
- beat 1.52每1.70s (move): 3 frames @ ~16.4fps
- beat 1.97每2.20s (move): 3 frames @ ~12.9fps
- beat 2.48每2.73s (move): 3 frames @ ~12.0fps
- beat 2.98每3.23s (move): 3 frames @ ~12.0fps
- beat 3.47每3.72s (move): 3 frames @ ~12.0fps
- beat 4.02每4.23s (move): 3 frames @ ~13.9fps
- beat 4.50每4.72s (move): 3 frames @ ~13.8fps
- beat 5.00每5.22s (move): 3 frames @ ~13.8fps
- beat 5.50每5.83s (move): 3 frames @ ~9.0fps
- beat 6.00每6.18s (move): 3 frames @ ~16.4fps
- beat 6.50每7.33s (move): 3 frames @ ~3.6fps
- beat 7.50每7.67s (move): 3 frames @ ~18.0fps
- beat 8.00每11.68s (move): 3 frames @ ~0.8fps
- beat 12.02每12.22s (move): 3 frames @ ~15.0fps
- beat 12.48每12.77s (move): 3 frames @ ~10.6fps
- beat 12.98每13.27s (move): 3 frames @ ~10.6fps
- beat 13.50每13.63s (move): 3 frames @ ~22.6fps
- beat 13.88每14.38s (move): 3 frames @ ~6.0fps

32 PNG frame(s). Read them in order; the filename encodes timestamp + why it was picked.

- `t=0.0s` **start** ↙ `.motiscope\video-a84dddf2\frames\frame_000_t0s_start.png`
- `t=0.233s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_001_t0.23s_move.png`
- `t=0.75s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_002_t0.75s_move.png`
- `t=1.108s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_003_t1.11s_move.png`
- `t=1.6s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_004_t1.6s_peak.png`
- `t=1.967s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_005_t1.97s_move.png`
- `t=2.483s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_006_t2.48s_peak.png`
- `t=2.833s` **keypose** ↙ `.motiscope\video-a84dddf2\frames\frame_007_t2.83s_keypose.png`
- `t=3.333s` **keypose** ↙ `.motiscope\video-a84dddf2\frames\frame_008_t3.33s_keypose.png`
- `t=3.717s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_009_t3.72s_move.png`
- `t=4.125s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_010_t4.12s_move.png`
- `t=4.5s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_011_t4.5s_peak.png`
- `t=5.0s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_012_t5s_peak.png`
- `t=5.483s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_013_t5.48s_peak.png`
- `t=6.091s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_014_t6.09s_move.png`
- `t=6.5s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_015_t6.5s_move.png`
- `t=7.333s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_016_t7.33s_move.png`
- `t=7.583s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_017_t7.58s_move.png`
- `t=8.267s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_018_t8.27s_peak.png`
- `t=9.017s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_019_t9.02s_peak.png`
- `t=9.841s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_020_t9.84s_move.png`
- `t=10.517s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_021_t10.52s_peak.png`
- `t=11.017s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_022_t11.02s_peak.png`
- `t=11.45s` **keypose** ↙ `.motiscope\video-a84dddf2\frames\frame_023_t11.45s_keypose.png`
- `t=11.75s` **keypose** ↙ `.motiscope\video-a84dddf2\frames\frame_024_t11.75s_keypose.png`
- `t=12.117s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_025_t12.12s_move.png`
- `t=12.617s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_026_t12.62s_peak.png`
- `t=13.125s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_027_t13.12s_move.png`
- `t=13.5s` **peak** ↙ `.motiscope\video-a84dddf2\frames\frame_028_t13.5s_peak.png`
- `t=13.767s` **keypose** ↙ `.motiscope\video-a84dddf2\frames\frame_029_t13.77s_keypose.png`
- `t=14.133s` **move** ↙ `.motiscope\video-a84dddf2\frames\frame_030_t14.13s_move.png`
- `t=14.533s` **keypose** ↙ `.motiscope\video-a84dddf2\frames\frame_031_t14.53s_keypose.png`

## Confidence

- **Measured** (reliable): duration, fps, segment boundaries, easing shape, stagger direction, holds/fades.
- **Visually estimated** (from the frames): which elements move, transform magnitudes (px/scale/rotation/opacity), colors, exact overshoot. Flag these as estimates when you build the spec.
