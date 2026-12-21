# Clip Manual

Skill untuk memotong video panjang menjadi klip pendek vertikal dengan kendali penuh.

Automatic clippers are fast but opaque: you get whatever moments and captions the tool picked. Sometimes you want control: choose the moment from the transcript, check the frames, set the layout, style the captions. This skill is the do-it-yourself pipeline with three boring, reliable tools: yt-dlp to fetch, faster-whisper to transcribe, FFmpeg to cut and render.

## The problem

- Hosted clipping services cost money per minute and decide the edit for you.
- Picking moments by scrubbing a two-hour video by hand is slow.
- Captions, aspect ratio, and layout need to match your channel, not a template.

## How to use

Requirements: `yt-dlp`, `faster-whisper`, and `ffmpeg` installed locally. Then give your agent this skill and a video you own or have rights to use:

```text
Clip the three strongest moments from this recording into
vertical shorts with burned-in captions.
```

The workflow:

1. **Fetch.** Download the source with yt-dlp, public media only, no login cookies.
2. **Transcribe.** Run faster-whisper locally to get timestamped text.
3. **Select.** The agent reads the transcript for self-contained moments (a complete thought, a punchline, a clear claim), then checks frames around each candidate so cuts do not land mid-gesture or on a blank screen.
4. **Render.** FFmpeg cuts each clip, converts to 9:16 (full-frame crop or blur-pad for landscape sources), and burns captions from the transcript timing.
5. **Review.** A human watches the clips before anything is published.

Example commands:

```bash
yt-dlp -f "bv*+ba/b" -o source.mp4 "<public video URL>"
ffmpeg -ss 00:12:30 -to 00:13:05 -i source.mp4 \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" \
  -c:a copy clip-01.mp4
```

## Limits and safety

- Only clip material you own or have permission to reuse. Re-uploading other people's work risks copyright claims and platform penalties for unoriginal content; when in doubt, do not publish.
- Never pass browser cookies to yt-dlp (`--cookies-from-browser` reads your logged-in sessions). Public downloads only.
- Transcription runs locally; nothing is uploaded to a cloud service.
- Automated moment selection is a draft. A human approves every clip before posting.

## License

MIT. See [LICENSE](LICENSE).
