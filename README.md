<p align="center">
  <img src="docs/assets/simbolo-sharpclips.png" width="112" alt="">
</p>

<h1 align="center">SharpClips AI</h1>

<p align="center"><strong>Turn long videos into clips ready to share.</strong></p>
<p align="center">Automatic clipping, editing, captions, and translation with AI on your PC. Free to use, with no subscription.</p>

<p align="center">
  <a href="https://sharpclipsai.com.br/?lang=en-US">Official website</a> ·
  <a href="https://sharpclipsai.com.br/?lang=en-US#demonstracao">Demos</a> ·
  <a href="https://github.com/alebcon12-eng/SharpClipsAI/releases/latest">Latest stable release</a> ·
  <a href="https://github.com/alebcon12-eng/SharpClipsAI/issues">Report an issue</a>
</p>

## Download for Windows

- [**Offline installer**](https://github.com/alebcon12-eng/SharpClipsAI/releases/download/4.3.7/SharpClipsAI_Setup_4.3.7_Offline_Windows_x64.exe) · **745 MB**. Includes Python, libraries, FFmpeg, Microsoft Visual C++, and the standalone WebView2 installer. Use the same file to install on other PCs.
- [**Lightweight installer**](https://github.com/alebcon12-eng/SharpClipsAI/releases/download/4.3.7/SharpClipsAI_Setup_4.3.7_Windows_x64.exe) · **15 MB**. Reuses compatible components and downloads missing dependencies during setup.

Both installers are for **SharpClips AI 4.3.7** on **64-bit Windows 10 or 11**. Both editions require internet access to download the AI models the first time. Disk usage depends on the models you install. Allow **35 GB** for the tested setup with Parakeet, Qwen with CUDA, Ollama for translation, dependencies, and caches. Allow additional space for your videos and clips. CUDA acceleration requires a compatible NVIDIA GPU. [System requirements](https://sharpclipsai.com.br/?lang=en-US#requisitos)

## What's new in 4.3.7

Set framing, channel branding, and credits in **Visual Composition** before choosing captions. Add a caption to a missed line by entering its start and end times. The manual facecam selector has a larger source frame and resize handles, and **Local Storage** has separate controls for clearing the clip and video libraries. [4.3.7 release notes](https://github.com/alebcon12-eng/SharpClipsAI/releases/tag/4.3.7) · [Full changelog](CHANGELOG.md)

## Create your first clip

1. Open **Home → AI Center**, select a profile, and start AI setup. Wait for the confirmation that the app is ready to create clips.
2. In **Create Clips**, select a file from your PC or a video from your library, or paste a supported link.
3. Choose the range, clip length, clip count, and aspect ratio. Set framing, the logo, and credits in **Visual Composition**, then choose a style in **Captions**. Preview the result and start processing.
4. In **My Clips**, watch, correct, or approve each result and download the MP4s. Use **Publications** to send approved clips to YouTube once your channel is connected.

**On this page** · [Import and NEXUS](#import-and-nexus) · [Automatic clipping](#automatic-clipping) · [Captions and translation](#captions-and-translation) · [Framing and branding](#framing-and-branding) · [Library and review](#library-and-review) · [Pro Editor](#pro-editor) · [YouTube Shorts](#youtube-shorts) · [AI Center](#ai-center) · [Settings and support](#settings-and-support)

## Import and NEXUS

- **Files from your PC.** Select or drop up to five MP4, MOV, MKV, or M4V videos at once. Record the creator and source URL to retain attribution.
- **Library.** Use a previously imported video, watch the original, or process it again with different settings.
- **Links.** Paste a video URL in **Create Clips**. Find additional options in **Settings → Advanced Tools → NEXUS Downloader**.
- **NEXUS Downloader.** Inspect supported public links and pages, see available formats and resolutions, and save video or audio. You can also import the video for clipping. NEXUS provides previews when available, a queue, download history, progress, cancellation, retries, format checks, caching, and diagnostics. Availability depends on the source site. Use content you have permission to save and edit.

## Automatic clipping

- **Local highlight selection.** The app analyzes speech, audio, and other source signals to suggest moments worth clipping. The review screen shows the score and contributing signals when enough evidence is available.
- **Timeline with source playback.** Analyze the whole video or limit the search to a range. Scrub through the original, use the current frame to set start and end points, and fine-tune the times manually.
- **Clip count and duration.** Let the app choose the count or set a limit. Pick a target of about 15, 30, or 60 seconds, or enter a custom length. The final count depends on how many suitable moments are found.
- **Aspect ratios.** Create vertical **9:16** clips (1080 × 1920), square **1:1** clips (1080 × 1080), or horizontal **16:9** clips (1920 × 1080).
- **AI Director.** Set the editorial goal, intensity, and target clip count for future analyses. Once configured and enabled, Ollama can assist with selection and draft titles and descriptions.
- **Progress and tasks.** Follow the processing stage, open task details, cancel jobs, or resume pending work in the Task Center. A short sound plays when a batch of clips finishes.

## Captions and translation

- **On-device transcription.** Select a spoken language to caption speech identified in that language, or use automatic detection. Keep the original language or translate by phrase with a local Ollama model. Portuguese, English, Spanish, French, German, and Italian are available independently as spoken and output languages.
- **19 caption styles.** The collection includes Comics, Cyberpunk, Urban Action, Travel Route, and Travel Journal. Compare animations in the Caption Studio cards and inspect the full frame in the FFmpeg preview. [Caption style demos](https://sharpclipsai.com.br/?lang=en-US#legendas)
- **Pricedown Black in Urban Action.** Use a copy installed in Windows or imported into the app. Impact serves as the fallback font.
- **Customization.** Set the font, size, text color, highlight color, and position. Use **Caption Studio** to adjust weight, outline, shadow, motion, timing, and words per group. Use Windows fonts or add TTF, OTF, or TTC files.
- **Presets.** Save caption settings to reuse, apply to a project, or associate with a channel. In **Create Clips**, save the current look for future clips from that channel.
- **Full-video transcription.** Open Caption Studio from Pro Editor or through **Tasks → Video Transcriptions**. Transcribe a complete file from the library, follow its progress, and use the transcribed media in an edit.
- **Per-clip corrections.** In **Edit Clip → Captions**, jump to a spoken line, correct the text, or transcribe it again to review suggestions. Use **Add Caption** to fill a gap with your own text and start and end times. Render the open clip again to apply the changes. The app updates the title, description, and hashtags based on the entire clip. Details show partial captions, fallback engines, and failure reasons where applicable.

<img src="docs/assets/caption-editor-en.png" width="360" alt="Add Caption form with start time, end time, and caption text">

## Framing and branding

- **Video layout.** Use the full frame or combine the main content and facecam in **9:16**. Detect or select the camera region, or use the video by itself. Adjust position, zoom, and fit. The app uses the full frame when automatic region detection is inconclusive.
- **Manual facecam selection.** Use a larger source frame and drag inside the selection to move it. Resize a rectangle by its corners or a circle by its side handle. Use the arrow keys for fine adjustments and Esc to cancel a drag.
- **Split screen and segments.** Build the upper and lower panels from regions of the original, adjust the divider and order, and save different framing for individual segments.
- **Circular facecam and zoom.** Select a circular camera region on the source frame and place it in the clip. Automatic zoom uses audio peaks and visual motion. Use **Next Highlight** to inspect the moments it finds.
- **Channel logo.** Import a PNG, JPG, or WEBP and choose a corner or position it freely. Adjust its size and opacity. The optional credits can use the recorded creator and source.
- **Custom outro.** Use a PNG, JPG, WEBP, MP4, or GIF from your PC. Customize the title, thank-you text, message, and logo. Adjust position, size, fit, duration, and transition. Preview the final seconds, use the artwork alone, or export without an outro.
- **Preview.** Open the original video and set the preview range to check about seven seconds with FFmpeg. Enlarge the preview to inspect framing, captions, branding, and credits before exporting.

## Library and review

- **My Videos.** Reopen the source video or URL, browse import history, associate videos with creators, and generate clips again. Confirm before deleting individual videos or selections. Rendered clips are retained when the original is deleted.
- **My Clips.** Play the MP4, search by title, creator, or ID, and filter by status, source video, or creator. Review revisions, time ranges, duration, and analysis details.
- **Creators.** Record names and handles, assign clips in bulk, and organize your library by channel. You can also remove and restore creators in the list.
- **Edit Clip.** Adjust the time range, aspect ratio, framing, captions, and text using a shared preview. Older revisions provide a shortcut to the current clip.
- **Pauses between phrases.** Analyze pauses at three strengths, listen to each interval, choose which ones to shorten, and preview the result. Restore pauses when needed.
- **Clip cover.** In **Review**, import an image or generate a cover from a clip frame. Enter text, choose a Windows or imported font, and download the PNG.
- **Editorial review.** Edit the title, description, and hashtags, or copy the description. Review the video's content and usage rights before approving or rejecting it. Approved clips are available in Publications.
- **Export and cleanup.** Download an MP4 or combine selected clips into a ZIP. Delete clips with confirmation while keeping the original recording.

## Pro Editor

- **Projects and exports.** Assemble original videos and clips from the library. Save and reopen your project or download exports from the project library.
- **Timeline.** Trim clip boundaries, split at the playhead, reorder or remove segments, zoom the timeline, and mute a segment. Undo, redo, save, and relink media files.
- **Full-video editing.** Open a recording in **My Videos** to analyze pauses in the original, listen to them, and apply selected edits. Export an MP4 in the original format, with captions if enabled.
- **Text-based editing.** When an analysis is available, jump to speech using transcript timestamps, select text to remove the matching interval, and review suggestions from the clipping workspace.
- **Finishing.** Adjust framing, apply Caption Studio presets, inspect a rendered frame, and edit the montage's title, description, hashtags, and credits.
- **Export.** Use the lightweight preview for navigation and a rendered FFmpeg frame to check captions. Export a **720 × 1280** vertical or **1280 × 720** horizontal MP4 with progress reporting, cancellation, and resume controls.

## YouTube Shorts

- **Connect with Google.** Authorize your channel in the browser from **Publications**. Select from approved clips in your library.
- **Immediate or scheduled publishing.** Select one or more clips, review titles and descriptions, and confirm rights, visibility, whether the content is made for kids, and whether it contains realistic altered or synthetic material. YouTube stores the schedule. The schedule list links to YouTube Studio.
- **Cover on upload.** Use the saved clip cover or select a different image. The app attempts to upload it after YouTube finishes processing the video. Thumbnail availability depends on the video format and channel.
- **Channel schedules.** Check **YouTube Studio → Analytics → Audience**, then record the observed peak times in SharpClips AI. Use those observations to suggest a time and apply it to a scheduled upload.
- **Queue and limits.** Videos upload sequentially. Daily upload limits vary by channel. If YouTube blocks an upload due to a daily limit or integration quota, the app reports it and retains pending clips for later.
- **Cleanup.** Clear pending queue items while keeping active uploads and accepted schedules. Clearing sent videos removes local upload history and keeps the videos on YouTube. You can also disconnect the account and clear the local connection data.

**Sign-in availability.** While Google verifies the integration, sign-in may be limited to test accounts. Integrated publishing is for YouTube. [Publishing demo and scheduling](https://sharpclipsai.com.br/?lang=en-US#publicacoes-youtube) · [YouTube upload limits](https://support.google.com/youtube/answer/57407?hl=en)

## AI Center

- **Hardware recommendations.** Detects the CPU, RAM, GPU, and VRAM and recommends a profile for your PC. Select a profile before setting up the models.
- **Budget PCs.** Parakeet TDT V3 0.6B ONNX INT8, with Faster-Whisper Small INT8 as a CPU fallback. **Midrange or high-performance PCs.** Qwen3-ASR 1.7B with Qwen3-ForcedAligner 0.6B for timing.
- **Setup.** Checks installed files, downloads missing components, tests the selected engine, and reports progress. Once verification succeeds, the AI Center shows that you're ready and links directly to **Create Clips**.
- **Advanced settings.** Choose the engine and device, set up Whisper or Qwen, configure model paths, verify CUDA and NVENC, and run a short test on a video in your library. Reports show the engine and device actually used. Control whether the app can fall back to the CPU or Whisper in supported configurations.
- **Local processing.** Analysis, transcription, translation with prepared models, layout, and rendering run on your PC. Component downloads, link imports, YouTube publishing, and update checks require internet access.

## Settings and support

- **Language.** In **Settings**, choose **Brazilian Portuguese (pt-BR), English (en-US), Spanish (es-ES), French (fr-FR), German (de-DE)**, or **Italian (it-IT)**. The installer and uninstaller offer the same six languages. Interface, spoken, and caption languages are independent.
- **Navigation.** Collapse the sidebar to make more room. Settings are grouped under **General** and **Local Storage**. The **About** page and sidebar link to the GitHub star page.
- **Local storage.** See the paths and disk space for AI models, clips, and imported videos. Clear the full clip or video library with separate confirmations. Change supported storage destinations with copy verification. Review and clear previews, disposable downloads, and files from the former image generator.
- **Installation and updates.** Choose the application folder and keep your existing library or create an empty one. If your library is on another drive, setup can locate it or restore its path. Use **About → Updates** to check for and install a new version.
- **Uninstallation.** The default option removes the app and keeps the library. Full removal shows paths and sizes before including managed data. Including managed videos and clips requires a separate confirmation. External originals outside the managed library stay at their source paths.
- **Diagnostics.** In **About**, review a report about an app or model setup failure and open a draft message to support. Installer errors show the stage, a summary, and the log path. On Windows, see `%LOCALAPPDATA%\SharpClips AI\installer-timings.jsonl` for the operations recorded during setup.
- **Feedback and support.** In **About**, write a suggestion or correction, copy it, or open a Gmail draft addressed to `sharpclipsai@gmail.com`. Optional donations via Pix are available in the app by QR code or by copying the payment code.

## Project and links

SharpClips AI was created by **Alexandre Chaves Fontoura de Plauda**. The Windows app uses Python, Flask, and WebView2, FFmpeg for media, and local AI models for transcription, alignment, and translation. See **About → Credits and Third-Party Technologies** for the components and notices.

[Release history](https://github.com/alebcon12-eng/SharpClipsAI/releases) · [Full changelog](CHANGELOG.md) · [FFmpeg source code](https://github.com/alebcon12-eng/SharpClipsAI/releases/tag/4.2.19#ffmpeg-source-code) · [Privacy policy](https://sharpclipsai.com.br/privacidade.html?lang=en-US) · [Terms of use](https://sharpclipsai.com.br/termos.html?lang=en-US) · [Data deletion](https://sharpclipsai.com.br/exclusao-de-dados.html?lang=en-US)
