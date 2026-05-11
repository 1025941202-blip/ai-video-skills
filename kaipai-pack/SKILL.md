---
name: kaipai-pack
description: Use this skill when the user wants Codex to operate a mirrored phone, open Kaipai, apply a bottom-tab 网感模板 to a generated video, save it to the phone album and draft, and optionally transfer the final video back to the computer. Trigger this whenever the user says 开拍, 网感模板, 手机镜像, 手机投屏, 套包装, 保存到相册, or wants the phone app workflow after a digital-human MP4 is ready.
---

# Kaipai Phone Template Packaging Workflow

## Scope

Use this workflow after a digital-human MP4 has already been generated on the computer and the user wants to package it in the Kaipai mobile app using the bottom "网感模板" tab.

The tested device path used vivo phone mirroring and vivo Office Suite. Other phones may use different mirroring and file-transfer tools, so treat vivo as the current reference path, not a universal requirement.

## Inputs

Collect or infer these before starting:

- Local source MP4 path on the computer.
- Phone brand and current mirroring tool.
- Whether the phone is unlocked and Kaipai is logged in.
- Target template, if the user specifies one.
- Whether the final video needs to be transferred back to the computer.

If the user does not specify a template, choose a clean professional "网感模板" rather than testing many options. In the tested run, "轻奢白·双语" worked as a fast default.

## Preferred vivo Path

### Transfer MP4 From Computer to Phone

1. Open vivo Office Suite.
2. Confirm the phone is connected.
3. Go to file management.
4. Open the "视频" category.
5. Use "导入电脑文件" to import the MP4.
6. Verify the video count increases or the new video appears at the top.
7. Check that the duration and file size look reasonable.

This path is more reliable than importing from a generic home-screen shortcut, because Kaipai is more likely to see the video in the phone media library.

### Open Kaipai Through Phone Mirroring

1. Open the phone mirroring window.
2. Launch Kaipai on the phone.
3. Create or start a new edit.
4. Select the imported MP4 from the phone's video library.
5. Tap "开始剪辑".

If the button does not respond on the first tap, wait briefly and tap again. Some mirrored-phone clicks need a second tap.

## Apply the Net-Sense Template

1. In the Kaipai editor, use the bottom navigation.
2. Tap "网感模板".
3. Do not use "文字快剪" if the user requested a packaging template.
4. Choose the requested template, or use a clean default such as "轻奢白·双语".
5. When "一键包装中" appears, wait until it completes.
6. Do not cancel during packaging.

## Inspect Before Saving

Quickly check the preview:

- The face is not covered by large text.
- The template does not crop the person badly.
- The captions or keywords are readable.
- The result still looks like a digital-human口播 video, not a chaotic effect demo.
- The aspect ratio is still the requested format.

If the template clearly damages the video, pick another template before saving.

## Save and Export

1. Tap the top-right "保存".
2. Wait for export to finish.
3. Confirm the success text.
4. Treat "已保存至相册和草稿" as the success signal.
5. Tap "完成" to leave the export screen.

Do not publish or share externally unless the user explicitly asks.

## Optional: Transfer Final Video Back to Computer

1. Return to the phone file-transfer tool.
2. Refresh the video or album category.
3. Sort or identify the newest exported video.
4. Export it to the computer.
5. Rename it clearly, for example:
   `kaipai-packaged-video.mp4`
6. Open the local file to confirm it plays before sending it to anyone.

## Other Phone Brands

For non-vivo phones, keep the same logic but swap the transfer/mirroring tool:

- iPhone: AirDrop, Finder, Photos import, or the user's mirroring tool.
- Android: the brand's desktop suite, USB media transfer, Nearby Share/Quick Share, or the user's mirroring tool.

The invariant is:

Computer MP4 -> phone media library -> Kaipai -> 网感模板 -> save to album/draft -> optional return to computer.

## Tested Issues and Fixes

- If Kaipai cannot see the video, re-import it through the phone suite's "视频" category instead of a generic import button.
- If ADB does not detect the phone, do not spend time debugging ADB when the phone suite GUI works.
- If the Kaipai edit button does not respond, tap again or reselect the video.
- If the user says "用下面的网感模板", immediately switch to the bottom "网感模板" tab.
- If the app reports free-template quota, continue only when the selected action is within the available quota or the user approves another option.

## Done Criteria

The task is done when:

- The video is imported to the phone.
- Kaipai has applied a "网感模板".
- The app confirms the video is saved to album and draft.
- If requested, the final packaged video has been transferred back to the computer and verified locally.

## Timing

- Phone already connected and source MP4 ready: usually 3-6 minutes.
- First-time phone/app setup or media library refresh issues: 8-12 minutes.
- Transfer back to computer: usually 2-5 extra minutes.

