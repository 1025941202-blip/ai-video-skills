# AI Video Skills

Two reusable skills for a fast digital-human video workflow:

- `digital-human`: operate the Focus Digital Human website to generate and download a digital-human video.
- `kaipai-pack`: use a mirrored phone to package the video in Kaipai with a "网感模板", then save and optionally transfer it back to the computer.

The current recommended full path is:

1. Generate a digital-human MP4 on the Focus Digital Human website.
2. Transfer the MP4 from computer to phone.
3. Use Kaipai's bottom "网感模板" tab to package the video.
4. Save to phone album and Kaipai draft.
5. Transfer the final video back to the computer if it needs to be sent, archived, or reused.

## Install

Copy the skill folders into the skill directory used by your assistant.

For Codex:

```bash
cp -R digital-human ~/.codex/skills/
cp -R kaipai-pack ~/.codex/skills/
```

For Claude Code:

```bash
cp -R digital-human ~/.claude/skills/
cp -R kaipai-pack ~/.claude/skills/
```

If GitHub download is unreliable, download or clone this repository once, zip the two skill folders, and send the zip file to teammates. They only need to unzip the folders into their local skill directory.

## Related Skill

For authorized voice cloning or text-to-speech preparation, use the separate IndexTTS2 authorized voice skill:

https://github.com/1025941202-blip/indextts2-authorized-voice-skill

Do not hard-code one person's local audio path in team-facing workflows. Each teammate should use their own local audio file or their own authorized voice-clone output path.

