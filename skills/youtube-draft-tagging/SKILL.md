---
name: YouTube draft tagging
description: >-
  use this when a YouTube draft (or MP4 + draft id) needs title, timestamps,
  brand-voice description, and optional Figma thumbnail via AssemblyAI + YouTube
  Data API
---
# YouTube draft tagging

End-to-end draft metadata for a YouTube video. Prefer API over browser. Never publish without an explicit human yes.

## Inputs
- Draft video id, Studio URL, or local/remote MP4 path
- Optional Figma frame/export URL(s) for thumbnail
- Optional `@` writing-revision / brand-voice doc
- Optional pointers to recent channel videos for tone matching

## Prerequisites (first run)
1. Google Cloud project with **YouTube Data API v3** enabled; OAuth client that can update the channel. If stuck, walk the owner through: `help me configure GCP access for this project`.
2. `ASSEMBLYAI_API_KEY` stored as a bot secret (secure input — never chat paste).
3. Brand description recipe locked (companion skill + memory). If missing, sample the last few public videos, draft the pattern, lock it.

## Pipeline
1. **Identify drafts** — map which staged videos the owner named.
2. **Transcript path (parallelize)** — prefer YouTube auto-captions via API when available so title/description can start without waiting on a full MP4. Also download MP4 (API first; signed-in browser only if private/API blocked). Send audio/video to AssemblyAI when captions are thin or missing. Keep transcript + working files under a folder keyed by video id.
3. **Title** — one clear title from transcript + on-screen promise. Match recent channel style. No fake claims.
4. **Chapters** — real topic boundaries only, YouTube format (`0:00 Intro`).
5. **Description** — run brand-voice recipe (hook → link/CTA → chapters → short walkthrough). Apply `@writing-revision` or equivalent rules. Persist a generator markdown under the bot workspace if the owner asks to lock tone.
6. **Thumbnail (optional)** — from Figma: open link, duplicate base frame, edit title text layer, adjust background/template if that is the channel pattern, export PNG, **resize under YouTube’s 2MB limit**, set on the draft via API.
7. **Write draft** — update snippet (title, description, tags if known) + thumbnail. Leave privacy as found (private/unlisted/draft). Never set public here.
8. **Report** — title, description preview, chapter count, thumbnail yes/no; ask only if they want **publish**.

## Failure modes
- No GCP/YouTube API: guided setup or browser Studio fallback with a clear warning.
- No AssemblyAI key and no usable captions: request secret; do not invent a transcript.
- Publish asked: stop and require explicit yes naming the video.

## Done when
Draft shows new title, description with timestamps, and thumbnail (if supplied), and publish is still a human decision.
