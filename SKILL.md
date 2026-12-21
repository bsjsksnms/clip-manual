---
name: clip-manual
description: Clip long videos into vertical shorts manually with yt-dlp, faster-whisper, and FFmpeg, choosing moments from the transcript. Use when the user wants full control over clip selection, layout, and captions.
---

# Clip Manual

Tools: `yt-dlp`, `faster-whisper`, `ffmpeg`, all local.

## Workflow

1. **Fetch** the source video with yt-dlp. Public media only. Never use `--cookies-from-browser` or any logged-in session.
2. **Transcribe** with faster-whisper, keeping word or segment timestamps. A small model is usually enough for moment selection; use a larger one for final captions if accuracy matters.
3. **Select moments** from the transcript: self-contained thoughts, clear claims, punchlines, emotional peaks. Note start and end timestamps with a little breathing room.
4. **Check frames** around each candidate cut (extract a few stills with FFmpeg) so clips do not start on a blank screen or end mid-gesture.
5. **Render** with FFmpeg:
   - Cut the segment.
   - Convert to 9:16: center crop for talking heads, blur-pad when cropping would lose important content. Never stretch.
   - Burn captions from the transcript timing, styled to the user's channel.
   - Normalize loudness if clips will sit next to each other in a feed.
6. **Hand over for review.** A human approves each clip before publishing. Report source, timestamps, and any caption fixes made.

## Safety

- Only process material the user owns or has rights to reuse. Warn about copyright and unoriginal-content penalties before clipping third-party work, and do not publish without explicit approval.
- Everything runs locally; do not upload source or transcript to cloud services.
- Keep the source file and transcript until the user confirms the clips, then clean up large intermediates.
