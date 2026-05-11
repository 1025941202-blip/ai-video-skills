---
name: digital-human
description: Use this skill when the user wants to generate a digital-human口播 video through the Focus Digital Human website or a similar browser-based数字人 platform. It covers choosing or creating a digital-human avatar, preparing local audio or authorized voice cloning, submitting text/audio, waiting for generation, downloading the MP4, and checking that the video is usable. Trigger this whenever the user says 数字人, 焦点数字人, 生成数字人视频, 克隆声音做视频, or wants Codex to operate the digital-human website directly.
---

# Digital Human Video Workflow

## Scope

Use this workflow to operate the current team-ready digital-human platform, Focus Digital Human (`pai-id.com`), from the browser and produce a downloadable MP4.

For now, default to Focus Digital Human because it is the tested platform. Other public digital-human websites can be added later after they are tested end to end.

## Inputs

Collect or infer these before starting:

- Target platform: default to Focus Digital Human.
- Account state: already logged in, or user must log in first.
- Digital-human state:
  - Existing avatar is available.
  - No avatar exists yet and the user needs to create one.
- Voice source:
  - A prepared local audio file.
  - A local authorized voice-clone/TTS output.
  - Text only, if the platform voice is acceptable.
- Script:
  - Test scripts can be 20-30 seconds.
  - Formal videos may be longer, commonly 2-3 minutes or whatever duration the user requests.
- Output location: usually the browser download folder.

Never hard-code a teammate's local audio path. Ask them to provide the actual local audio path or the output path from their voice-cloning workflow.

## Voice Preparation

If the user needs cloned voice audio, use the team's authorized voice workflow before starting the digital-human generation.

Recommended reference:

`https://github.com/1025941202-blip/indextts2-authorized-voice-skill`

Use only voices the user has permission to clone or synthesize. If the user already has a finished audio file, upload that file directly and skip voice generation.

## Avatar Branches

### Existing Avatar

Use this path when the account already has the desired digital-human avatar.

1. Open the current browser tab if Focus Digital Human is already visible.
2. Go to "我的数字人" or the equivalent avatar library.
3. Select the target avatar by the name the user provides.
4. Start video creation from that avatar.

### No Avatar Yet

Use this path when the account does not have the desired digital-human avatar.

1. Confirm the platform's current upload requirements in the UI.
2. Ask the user for the required source material, such as a clear portrait video, speaking sample, or photo/video package.
3. Upload the source material through the platform's avatar creation flow.
4. Wait for training, review, or platform processing if required.
5. Once the avatar appears in the avatar library, continue with the existing-avatar path.

If creation requires identity verification, human review, or paid quota, stop and tell the user exactly what is blocking the next step.

## Fast Browser Workflow

1. Use the user's current Chrome tab if the platform is already open.
2. Confirm the page is the real Focus Digital Human page, not an extension or helper page.
3. Choose the avatar path:
   - Existing avatar: select it directly.
   - No avatar: create it first.
4. Prepare content:
   - Upload local audio if the user has provided audio.
   - Paste or import script text if the platform generates the voice.
   - Keep test scripts short, but do not shorten formal scripts unless the user asks.
5. Start generation.
6. Wait for the platform job to finish.
7. Download the generated MP4.
8. Check the local file:
   - It exists in the expected download folder.
   - It has normal duration.
   - It is vertical or in the requested aspect ratio.
   - It has video and audio streams.
   - It opens in the local player.

## Tested Issues and Fixes

- If Chrome shows `ERR_BLOCKED_BY_CLIENT` on a `chrome-extension://...` page, this is not the digital-human website failing. Return to the real `pai-id.com` tab and continue.
- If the user says the page is already open, do not open a different browser or start over. Use the visible Chrome tab.
- If the user says to upload a prepared cloned audio file, do not run voice cloning again.
- If the downloaded filename is a random hash, identify the newest MP4 in the download folder and verify it before moving on.
- If the platform quota, login, or payment screen blocks generation, report the exact blocker instead of continuing to click around.

## Done Criteria

The task is done when:

- The digital-human video has been generated.
- The MP4 has been downloaded to the computer.
- The file plays locally with video and audio.
- Any next workflow, such as phone packaging in Kaipai, has a clear input file path.

## Timing

- Existing avatar plus prepared audio: usually 5-10 minutes, excluding platform queue time.
- Existing avatar plus voice generation: add the voice-generation time.
- New avatar creation: depends on platform processing and may take much longer.
- Formal 2-3 minute videos may take longer to generate and download than short test clips.

