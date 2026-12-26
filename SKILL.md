---
name: pro-video-editing
description: Industry-standard video editing and post-production workflow for turning raw footage into finished, publish-ready videos. Use when the user asks to edit a video, plan an edit/storyboard/timeline, cut footage, fix pacing or rhythm, design transitions/J-cuts/L-cuts, mix dialogue/BGM/SFX audio, add captions/subtitles, grade color, review a rough cut, or export videos for YouTube, TikTok, Reels, Douyin, Bilibili, or client delivery. Works for both human NLE guidance (Premiere, DaVinci Resolve, Final Cut, CapCut/Jianying) and programmatic editing (FFmpeg, Remotion, MoviePy).
---

# pro-video-editing

Turn raw footage into a tight, engaging, publish-ready video using proven film and short-form editing standards. Assume the user may be a beginner who wants concrete decisions, exact numbers, and finished output rather than jargon lectures.

## When to Use

- The user wants to edit, trim, sequence, or review video footage to produce a finished cut ("剪辑", "出片", "粗剪", "精剪").
- The user needs an editing plan, timeline/EDL breakdown, shot list, or FFmpeg/Remotion/MoviePy editing parameters.
- The user asks to improve retention, pacing, transitions, sound design, captions, color consistency, or export quality.
- The user wants a video optimized for short-form platforms (TikTok, Reels, Shorts, Douyin) or long-form/client delivery (YouTube, Bilibili, corporate promo).

## Core Priority Hierarchy (Rule of Six)

When two editing choices conflict, resolve them strictly in this order (adapted from Walter Murch's *In the Blink of an Eye*):

1. **Emotion (51%)** - Does the cut make the viewer feel the intended reaction? Never sacrifice emotion just to preserve spatial continuity.
2. **Story (23%)** - Does the cut move the message or narrative forward? If a shot adds no new information or feeling, cut it.
3. **Rhythm (10%)** - Does the cut land at the right beat and breath? For fast-paced short-form, rhythm absorbs extra weight (up to ~19%) from continuity rules.
4. **Eye Trace (7%)** - Keep the viewer's focal point in the same screen region across consecutive cuts so their eyes do not jump awkwardly.
5. **2D Screen Plane (5%)** - Respect the 180-degree axis in dialogue or directional movement so viewers know who faces whom.
6. **3D Space (4%)** - Keep physical geography believable (where doors, objects, and rooms connect).

## The Six Essential Editing Elements

Audit every video across all six layers before finalizing:

- **Visuals & Shot Selection (画面与景别)**: Vary shot sizes (wide/establishing, medium, close-up) to guide attention. Use B-roll (hands, screens, environments, reactions) to illustrate spoken words and cover jump cuts.
- **Structure & Pacing (结构与节奏)**: Control Average Shot Length (ASL) in waves (short-long-short or long-short-long) instead of flat, mechanical equal-length cuts. Give emotional peaks breathing room.
- **Transitions & Motion (转场与衔接)**: Default to clean **Hard Cuts** (85%+ of edits). Use dissolves only for time jumps or act breaks. Never add flashy transitions just to decorate; a good transition is invisible.
- **Sound Design (声音设计)**: Treat audio as 50% of the perceived quality. Layer four tracks: (1) Dialogue/VO, (2) Continuous ambience/room tone, (3) Intentional SFX (whooshes, hits, clicks), and (4) Background music (BGM).
- **Text & Captions (字幕与包装)**: Burn in concise key lines so the video works on mute. Keep all text inside safe zones (avoiding bottom UI buttons and right-side icons on vertical 9:16 video).
- **Color & Exposure (色彩与曝光)**: Match exposure, white balance, and contrast across adjacent shots first (correction), then apply one consistent creative look (grading).

## High-Impact Editing Techniques

### Invisible Cutting & Timing Rules (24 fps baseline)

- **J-Cut (Pre-Lap)**: Start the next shot's audio before its picture appears (lead by 6 to 18 frames / 0.25s to 0.75s) to pull viewers smoothly into a new scene or speaker.
- **L-Cut (Trail)**: Let the current speaker's audio linger over the listener's reaction shot or B-roll (trail by 12 to 24 frames / 0.5s to 1.0s).
- **Match on Action**: Cut mid-movement (door opening, hand reaching, head turning) and trim 2 to 4 redundant frames at the cut point so motion feels seamless and crisp.
- **Dissolves**: Commit to 24 to 48 frames (1.0s to 2.0s). Avoid short 6 to 10 frame dissolves because they look like accidental glitches.
- **Continuous Room Tone**: Lay steady ambient tone underneath dialogue edits with 12-frame crossfades so cuts never drop into dead digital silence.

### Short-Form & Attention Structure

- **First 3-Second Hook**: Open immediately on tension, result, or curiosity (contrarian claim, visual before/after jolt, or cold open at the stakes). Cut greetings, logos, and throat-clearing.
- **Pattern Interrupts**: Change framing, angle, B-roll, text callout, or audio cue every 3 to 5 seconds (or before the viewer predicts the next frame) to reset attention.
- **Payoff Arc**: Every hook must deliver a clear payoff (answer, reveal, twist, or takeaway) with no trailing filler. Cut the video the moment the payoff lands.
- **Visual-First Restraint**: Cut narration that only describes what viewers can already see. Show, do not over-explain.

### Music & Rhythm Matching

- **Hard Beat Sync**: Cut precisely on drum hits or accents for high-energy reels, ads, and trailers.
- **Soft/Emotional Sync**: Cut within the emotional phrase (rising/falling energy) rather than rigidly on every beat for documentaries, vlogs, and storytelling.
- **Trim Fat First**: Cut dead air, filler words ("um", "uh", long breaths), and redundant setups aggressively (often 20% to 30% of raw runtime) before polishing transitions.

## Audio Mixing & Color Standards

Mix in this exact order: **Dialogue -> SFX/Ambience -> BGM**. Never let any peak exceed 0 dB (clipping causes harsh distortion).

| Layer / Target | Level Guideline | Processing Notes |
| --- | --- | --- |
| Dialogue / Voiceover | -12 dB to -6 dB | High-pass below 80 Hz, cut mud 200-400 Hz, boost clarity 2-5 kHz, compress 3:1 (3-6 dB GR), de-ess 5-8 kHz |
| SFX & Foley | -20 dB to -10 dB | Subtle accent cues under BGM peak; occasional hits up to -8 dB |
| BGM (under speech) | -30 dB to -20 dB | Apply auto-ducking so music drops under dialogue |
| BGM (no speech) | -18 dB to -12 dB | Swell smoothly in gaps and transitions |
| Final Mix True Peak | -3.0 dB to -1.5 dB | Leave headroom for platform re-encoding |
| Online Video Loudness | -14 LUFS integrated | Standard for YouTube, TikTok, Reels, Bilibili |
| Podcast / Speech-only | -16 LUFS integrated | Consistent voice-led loudness |

For color:
- Lock project and export color space to **Rec. 709** (SDR) so colors match across phones and browsers.
- Neutralize exposure and skin tones first; keep saturation natural and consistent across cuts.

## Standard 6-Step Editing-to-Export Workflow

1. **Ingest & Cull (素材整理与剔除)**: Organize clips by A-roll (main story/speech), B-roll (cutaways), audio, and music. Delete unusable, shaky, or out-of-focus takes immediately.
2. **Rough Cut / Structure (粗剪定骨架)**: Build the complete story using **A-roll + voice only**. Cut aggressively for clarity, hook, and emotional flow. Do not touch transitions or color yet.
3. **Fine Cut / Rhythm & Flow (精剪调呼吸)**: Add B-roll, apply J-cuts/L-cuts/match-on-action, create wave-like shot durations, tighten dead air, and add pattern interrupts.
4. **Audio Polish & Mix (声音处理与混音)**: Clean dialogue noise, lay continuous room tone, place SFX on key cuts/actions, add BGM with ducking, and normalize to -14 LUFS.
5. **Color & Packaging (调色与字幕包装)**: Match shot exposure/white balance, apply subtle consistent grade, burn in readable safe-zone captions, and add minimal titles/lower thirds.
6. **QA & Export (质检与导出)**: Run the verification checks below, then export with platform-ready specs.

## Export Specs Cheat Sheet

- **Container & Codec**: MP4 with H.264 (Main or High profile) for universal compatibility.
- **Frame Rate**: Match source footage (24, 25, 30, or 60 fps). Do not force mismatched frame rates.
- **Resolution & Bitrate (SDR)**:
  - 1080p (24-30 fps): 12 to 20 Mbps VBR (use 25-30 Mbps for 60 fps fast action).
  - 4K / 2160p (24-30 fps): 35 to 65 Mbps VBR (use 55-85 Mbps for 60 fps fast action).
- **Audio**: AAC-LC, stereo, 48 kHz, 320 kbps.
- **Color Tag**: Rec. 709 (BT.709).
- **Streaming Flag**: Enable FastStart / "Optimize for Network Streaming".

## Pre-Export QA Checklist (Mandatory Tests)

Before declaring a cut finished, run or instruct these exact checks:

1. **Mute Watch Test (静音看片)**: Watch once with sound off. Verify visual flow, hook clarity, and caption readability without audio.
2. **Blind Listen Test (闭眼听声)**: Listen once without looking at the screen. Verify dialogue is clean, transitions feel smooth, no abrupt silence drops, and BGM never fights speech.
3. **Phone Speaker Check (手机外放检查)**: Preview on a small speaker or laptop to confirm vocals cut through clearly.
4. **Peak & Flash Check (爆音与错帧检查)**: Confirm no audio peaks hit 0 dB and no stray 1-frame black/flash gaps sit between cuts.
5. **First 3 Seconds Check (黄金3秒检查)**: Ask whether a scrolling stranger understands the stakes or curiosity immediately at second 0 to 3.

## Gotchas (Common Amateur Mistakes)

- **Hard-syncing audio and video on every cut**: Creates choppy, robotic edits. Overlap audio with J-cuts and L-cuts instead.
- **Transition spam**: Spinning, zooming, or flashing between every clip screams amateur. Use hard cuts unless the transition signals time, place, or energy change.
- **Loud background music**: If viewers strain to hear dialogue over BGM, they leave. Keep music -20 dB to -30 dB under speech.
- **Uniform shot lengths**: Five 4-second shots in a row feel hypnotic and boring. Alternate tight fast cuts with occasional breathing room.
- **Skipping room tone**: Hard-cutting dialogue leaves awkward dead silence that exposes edits instantly.
- **Cutting too late**: Leave out slow intros, "hey guys", and post-payoff rambling. Start late, end early.
