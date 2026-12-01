# 4.3.9 — December 1, 2026

## Faster previews and more useful clip search

- A new clip preview plays with its original audio while captions are being prepared. Changing the layout or caption style reuses the transcription for the same sample and keeps the playhead in place.
- Use moment search to describe what to look for in the spoken audio. Separate alternatives with commas. Clips with supporting speech appear first, and suggestions with no clear match are labeled. The same reaction is less likely to appear twice.
- Live Replay saves recent footage from supported public streams and opens it in Editor Pro. Captions can run in the background.
- Add a short opening hook, choose its position and duration, and preview it before rendering.

## Editor, AI setup, and Windows reliability

- Fixed a rounding error that could return the clip editor to the Range tab and block previews or rendering even when the timeline was already within the original clip.
- Re-exporting a cut works when temporary files and the output are on different drives.
- Searching a large clip library takes less time and preserves its search results and pagination.
- The Whisper model validated during setup is the same model recorded for the queued job.
- AI model setup shows download activity and progress where available. It can report an inactive transfer and retry through the standard download route.
- Closing SharpClips AI shuts down its own background processes, including local Python and FFmpeg workers.

# 4.3.8 — November 30, 2026

## Windows performance

- The timeline now groups rapid scrub events so the player can seek to the latest position without repeating work for every drag event.
- Clip previews reuse media information for the same source and refresh it when the file changes.
- Whisper can reuse completed language checks and partial transcripts for identical audio and settings. Failed runs can be retried.
- When an opaque source completely fills the output at the same aspect ratio, rendering skips the hidden blurred background.
- FFprobe checks the temporary MP4 before SharpClips replaces the previous export.

# 4.3.7 — November 30, 2026

## Clip creation and editing

- **Visual Composition** is now a separate step before **Captions**. Set the framing, channel logo, and end credits first, then choose a caption style.
- Under **My Clips → Edit Clip → Captions**, select **Add Caption** and enter the text and its start and end times. Use **Render Again** to apply it to the open clip. This also works when automatic transcription left an interval empty.
- The manual facecam selector shows a larger source frame. The drag stays active when the pointer leaves the frame. Drag the corner handles to resize a rectangle or use the side handle to resize a circle. Use the arrow keys for fine adjustments and Esc to cancel a drag.
- **Settings → Local Storage** shows the folders for AI models, clips, and library videos. Separate actions clear the full clip library or the full video library after confirmation. Clearing the video library removes the imported sources, so rendering an existing clip again requires its source video.
- The home screen headline is now “From long videos to viral clips.”

# 4.3.6 — November 30, 2026

## Qwen captions

- Qwen runs a second pass to find quiet speech in gaps left by the first detection pass.
- When the first transcription is inconclusive, Qwen tries again with a little more audio around the phrase.
- Recovered speech is checked against the selected language and aligned to the audio. Passages with partial alignment are flagged for review.
- To apply the improvement to a saved clip, open **Edit Clip → Captions** and transcribe the clip again. The new Qwen transcription uses the updated speech detection.

# 4.3.5 — November 30, 2026

## Video and clip editing

- **My Videos → Edit Video** opens the full recording with a player and timeline. Analyze pauses in the original file, listen to each interval, choose which ones to shorten, undo edits, and export an MP4 in the original format with captions if enabled.
- **My Clips → Edit Clip** brings the time range, framing, captions, pauses, title, description, hashtags, review, and cover together on one screen. Returning to the list restores your search, filters, and scroll position.
- **Re-render** applies changes to the open clip. The library displays its latest revision, and older revisions link to the current one. Existing revisions are organized as well.
- A shared preview follows your edits across **Framing**, **Captions**, **Pauses Between Phrases**, **Clip Text**, and **Review**. Enlarge opens the player above the editor and lets you return to the previous position.

## Previews, framing, and covers

- Standard previews run for about seven seconds. Use the start and end markers on the source video to choose the preview range. The range is independent of the analysis used to generate clips.
- Appearance changes reuse speech and framing analysis when available. Previews render at a lower resolution. Exports use the chosen resolution.
- Select a **circular facecam** directly on the source frame. Move or resize the circle with the mouse or keyboard, then set its position and size in the finished clip. Split screen retains its layout and manual selection options.
- **Automatic zoom on highlights** uses audio peaks and visual motion. **Next Highlight** cycles through detected moments. In the circular layout, zoom applies to the main content while the facecam stays in place.
- In **Review → Clip Cover**, choose an image from your PC or generate a cover from a frame. Add text and choose a Windows or imported font. Download or replace the cover. In **Publications**, use the saved cover or choose an image for the upload. The app attempts to upload it after YouTube processes the video. Thumbnail availability depends on the video format and channel.

## Captions and pauses

- Selecting a **spoken language** limits new captions to speech identified in that language. Automatic detection remains available. The translation setting applies to accepted speech.
- **Customize Captions** appears above the gallery. Samples animate on hover or keyboard focus. The color pickers are compact, and the bottom position fits two lines of captions.
- **Pauses Between Phrases** compares the sound level of each interval with the surrounding speech. The **Strong** setting accepts more pauses with continuous background sound and preserves regions with speech or audio peaks. Listen, select, preview, and render the intervals you want to shorten.

## Interface

- The minimize, maximize, restore, and close controls match the app theme. The collapsible sidebar animates when opened or closed.
- Settings are organized under **General** and **Local Storage**. Appearance settings are available when creating or editing a clip. All six interface languages remain available.
- Removed the glow behind the logo. Aligned the frame picker, facecam controls, and cover actions in wide and narrow windows.
- **About** and the sidebar link to the GitHub star page. **I've Already Starred** hides the sidebar shortcut on that PC.

# 4.3.4

- Added Cyberpunk, Urban Action, Travel Route, and Travel Journal caption styles.
- Comics highlights each word in yellow with a short animation.
- Urban Action recognizes Pricedown Black after it is added to the local library.
- Podcast is hidden from the style picker for new clips.

# 4.3.3

- The AI Center shows profile recommendations and RAM and VRAM values in the interface language.
- Improved translations for hardware profiles and setup messages.

# 4.3.2

- Improved translations in clip creation, Pro Editor, NEXUS, and publishing.
- Google sign-in responses and errors use the app language.
- Localized diagnostic drafts and installation and removal messages.
- Pro Editor adapts to narrow windows.

# 4.3.1

- The installer lets you select the language and shares the preference with the app.
- The uninstaller reads the linked library's language before opening.
- Installation and removal windows have a sidebar, connected steps, and resized controls.
- Local catalogs cover installer, interface, and in-progress operation messages.

# SharpClips AI release history

## 4.3.0 — Animated outros and app language

- Choose PNG, JPG, WEBP, MP4, or GIF outro artwork from your PC. Customize the title, thank-you text, and message over the artwork.
- The interface is available in Portuguese, English, Spanish, French, German, and Italian. The interface language is independent of caption language.

## 4.2.23 — Timeline, pauses, and rendering

- The blurred background drops frames before scaling and blurring when the source frame rate is at least 25% higher than the output frame rate.
- Ctrl-clicking or middle-clicking internal navigation keeps it in the same window.
- The stable release adds source playback during range selection, aspect ratio cards, and pause review before rendering.

## 4.2.22 — Clip adjustment preview

- Adjust a clip's start, end, and aspect ratio with the source video and timeline open.
- Pause analysis uses actual gaps in speech, adapts to quiet background noise, and explains when it finds no pauses it can shorten.
- Removed caption banner templates from the customization controls.

## 4.2.21 — Range picker preview

- Added aspect ratio cards for 9:16, 1:1, and 16:9.
- Added a gallery of 14 caption banner templates, rendered thumbnails, and customization options.
- Select a range with the source video open, a timeline, in and out markers, and precise timing controls.

## 4.2.20 — Editing preview

- Split-screen editing for existing clips with independent regions, an adjustable divider, and per-segment framing.
- Selectively shorten pauses in completed clips and restore them in a new revision.
- Request local transcription suggestions for part or all of a clip and apply them manually.
- Configure caption banners and a default style per channel. The wizard can limit the analysis range.

## 4.2.19 — Alternative way to activate the app

- When Windows blocks renaming the staged program folder, the installer attempts to copy the verified files to activate the app. The log distinguishes the two operations.
- The previous installation remains available for recovery if file copying or writing the launcher fails.

## 4.2.18 — Installer activation

- The installer retries when Windows temporarily blocks the program folder swap. The log records the result and code for each attempt.
- Empty folders from interrupted installs are freed before downloads begin. Files in incomplete folders are preserved, and setup asks you to choose another destination.

## 4.2.17 — Titles and descriptions based on the whole clip

- When rendering a correction, SharpClips AI uses the full clip to suggest a title, description, and hashtags. The transcript includes the user's caption corrections.

## 4.2.16 — Refresh clip text after caption corrections

- Rendering a clip with corrected captions regenerates its title, description, and hashtags based on the revised transcript.
- The corrected revision keeps its credits and source link and is available for review in **My Clips**.

## 4.2.15 — Per-clip caption corrections

- In **My Clips**, correct captions by segment and render the edited clip. The new revision is available for review, and the previous revision stays in the library.
- In **Publications**, clear local upload history with confirmation. Videos already on YouTube, the upload queue, and future schedules are retained.
- The **AI Center** reports when the selected profile passes setup checks and links directly to **Create Clips**.

## 4.2.14 — Shorts scheduling and diagnostics

- Native YouTube scheduling with a date and time, a list of confirmed schedules, and audience times recorded from YouTube Studio.
- Clear pending clips from the upload queue with confirmation while retaining active uploads and accepted schedules.
- Review diagnostics for application, model setup, and installation errors, and open a support email draft.
- Added CPU, RAM, and GPU icons in the AI Center and transparent taskbar and desktop icons.

## 4.2.13 — YouTube Shorts publishing

- Use **Connect with Google** to authorize SharpClips AI in your browser.
- Select and review multiple clips in one upload queue. Pending clips remain queued if a YouTube limit is reached.

## 4.2.12 — Installer diagnostics

- The setup log identifies the stage, operation, and original error. The failure screen shows the diagnostic log path.
- The Publications panel can upload to YouTube Shorts when YouTube sign-in is configured.
- The taskbar icon uses a transparent background and takes up more of its available space.

## 4.2.11 — In-app updates

- The Windows app checks for new releases when it opens and lets you install updates from **About**.
- The feedback form uses consistent spacing and validates input in the panel.

## 4.2.10 — Feedback and suggestions

- Write a message in **About** and open a Gmail draft with the recipient and version already filled in.
- Copy the message to your preferred email app.

## 3.8.1 — Setup wizards and per-component progress

- Continuous layout with a step panel and transitions within the wizard.
- Actual download progress, resumption of existing attempts, and timing logs for each phase.
- Explicit confirmation for managed data removal, with steps for preserving media and projects.

## 3.8.0 — Redesigned installer and uninstaller

- A dark theme across all steps, a continuous orbit animation, and redesigned native controls.
- Installation and removal confirmations show a summary of your choices.
- Progress and logs are available during installation and removal.

## 3.7.9 — Startup and installation hotfix

- The splash screen uses the official transparent logo and the reference animation.
- The accessibility shortcut appears when using Tab.
- Navigation preserves the AI Center's verification message.
- The installer uses SharpClips branding, orbit animation at startup and completion, and expandable details.

## 3.7.8 — Startup screen

- The startup screen stays visible for at least 1.5 seconds after the logo loads. The main window opens once it is ready and that time has elapsed.

## 3.7.7 — AI Center and library

- A five-step AI Center with actual checks for speech, the encoder, and folders, plus optional translation.
- A compact Home screen, official startup logo, and full credits in **About**.
- Use custom outro artwork, a template, or no outro card. Optionally remove the former image generator's files from **Storage**.
- Immediate uploads and scheduling in **Publications**, bulk selection in the library, and clip assignment to creators.
- Setup clears recognized backups. The uninstaller lets you choose which managed data to remove.

## 3.7.6 — Outro designer

- Interactive layout with per-element movement, resizing, and editing.
- Imported artwork with visual fit controls and on-demand rendered playback.

## 3.7.5 — Gallery and interface consolidation

- Caption demos focus on the text and use the same animation as the full video. Animated samples use a font available on the PC.
- Layout and outro controls show the settings relevant to the selected format and base layout.
- Diagnostics, transcription, and selection show the current stage. Analyzed audio and encoded frames use actual measurements.
- The SharpClips theme brings together panel, button, focus, and navigation styles.

## 3.7.4 — AI setup wizard and outro artwork

- Four guided setup steps with a download review.
- Outro artwork can use DreamShaper 8 or a faster LCM variant that reuses Stable Diffusion 1.5.
- NVENC is tested separately from transcription, with guidance based on the encoder result.
- AI setup shows transfer activity and supports cancellation and reuse of existing environments and models.

## 3.7.3 — CUDA recovery

- The AI Center offers the official NVIDIA installer when Windows detects the GPU but CUDA checks fail.
- **Restart App** reopens SharpClips AI with updated Windows environment variables and runs diagnostics again.
- When engine acceleration is unconfirmed, the recommendation uses the CPU.

## 3.7.2 — Library recovery in the Windows installer

- The installer validates the saved library path and opens recovery if it is unavailable.
- Locate the library, reconnect the drive and retry, create a separate library, or cancel.
- When you locate a moved library, setup offers to update its internal references after confirmation and create a backup.
- Installer messages retain accented characters. Compatible dependencies are validated, and caches from earlier app names can be reused.

## 3.7.1 — Captions, AI Center, and rendering

- Burst shows one uppercase word at a time with its own entrance animation and measured start and end times. Phrase-timed translations require another style or a word-aligned track.
- Demos show the entire frame in all three aspect ratios. The creation preview uses transcribed speech when available and reuses cached analysis when appearance settings change.
- The AI Center groups transcription, video encoding, and artwork. The plan shows model weights, space reserves per drive, and device alternatives. Video quality is independent of the caption profile.
- Background subprocesses use consistent console settings. Phase-level process diagnostics record executable names and identifiers.

## 3.7.0 — SharpClips AI

- Updated clip creation with a caption gallery, language-specific settings, and outros using imported artwork or optional local generation. The preview uses the same layout settings as the MP4.
- SharpClips AI branding for the app, executable, installer, and shortcuts. The existing library stays at its validated location, and you can create an empty library.
- New **Home** screen with initial setup, profiles, and the AI Center. A profile activates after a test transcription. The wizard reuses existing weights and asks before new downloads or switching Qwen engines.
- Set up, repair, and inspect installed models in **Home**. Projects and creative work retain job preferences. Image generation runs independently of transcription.
- Diagnostics distinguish the app's Python 3.13 runtime from Qwen's isolated Python 3.12 runtime. CUDA validation checks visible adapters and requires the model and aligner to use the same device.

## 3.6.6 — Rebranding

- Official branding for the app, shortcuts, Windows installer, and executable.
- New installations use SharpClips AI directories.
- The updater recognizes existing libraries by path and makes consistent copies of their linked legacy databases.

# Veytrona Studio 3.6.5

- End credits prioritize custom artwork and locally generated images. Ready-made templates are in a collapsed section.
- An optional PyTorch and Diffusers component generates backgrounds independently of transcription.
- The wizard offers download confirmation, inference validation, progress, cancellation, and reuse of artwork by channel.
- The Advanced section uses compact cards, header help, and indicators for installation defaults.

# Veytrona Studio 3.6.4

- The gallery shows animated samples for all 15 caption styles in the same frame for comparison.
- Language selectors use local icons and support keyboard navigation.
- The outro designer includes five animated templates, custom artwork, and per-element settings.
- **My Clips** displays status by platform and has a dedicated row for ZIP selection.
- Video previews reuse recent renders and cancel outdated requests.
- Previously saved channel styles remain available for existing associations and legacy routes.

# Veytrona Studio 3.6.3

- Clip creation is organized into source video, settings, captions, layout, advanced options, and generation.
- The preview renders at the output resolution and scales down the MP4 delivered to the interface.
- Rebuilt the gallery with all 15 styles. Improved the readability and distinction of Highlighter, Neon, Podcast, Gamer, and Shorts.

# Veytrona Studio 3.6.2

- Redesigned creation with a vector wave upload area, accessible pill controls, a source thumbnail, and grouped branding controls.
- Libraries use cards with actual thumbnails, download selection, and prominent export controls.
- Diagnostic indicators, generation tracking, and transitions that respect reduced-motion preferences.

# Veytrona Studio 3.6.1

- Larger previews and caption galleries in creation, clip review, and export, with supported file types displayed during import.
- Demos pause when hidden or when reduced motion is enabled. Creation shows AI readiness, queue wait, and progress reported by the engine.
- FFmpeg diagnostics and source-based Qwen setup reuse the Windows background process flag. Reproducing the reported Qwen and Ollama issue on native Windows was still pending.

# Veytrona Studio 3.6.0

- NEXUS diagnostics show the error category, extractor version, and retry guidance.
- Preflight checks, per-task AI profiles, and actions that retain clip settings.
- Proportional facecam with fill and zoom. Editable credits with a local image and a preview using the MP4 renderer.
- Shorts, Podcast, and Gamer captions, plus safe margins, colors, boxes, and effects.
- Local storage inspection, verified transfer of managed files, and cleanup by list.
- New Windows executable and an installation transition that verifies the library before activation.

# Veytrona Studio 3.5.1

- Larger caption gallery cards, with demos for all 12 styles rendered by the Studio engine.
- A prominent clip preview with an expanded mode, loading feedback, and an indication of whether it shows layout, outro, or positioning.
- Settings summarize engine setup, evidence of Qwen transcription, and acceleration availability. Technical preferences are in advanced options.

# Veytrona Studio 3.5.0

- Delete originals and clips individually or in bulk, with confirmation.
- Switch videos during generation while keeping the job accessible from **Tasks**.
- Manually position the logo and captions in the output frame with a pointer or the keyboard.
- Removed duplicate legacy shortcuts from settings. Existing routes retain compatibility.
- The installer lets you choose the program folder and create a separate empty library.

# Veytrona Studio 3.4.0 · Automatic clipping

- Opens directly to **Create Clips**, with **My Videos** and **My Clips** in the navigation.
- Clip creation includes all 12 caption styles, both languages, and controls for facecam, logos, and credits.
- Channel presets and logo files are recorded per job. The credits card uses the channel logo.
- From the gallery, adjust a clip range, save a new revision, or download an individual MP4 or the batch as a ZIP.
- Older editing projects remain available in **Settings**. Qwen3-ASR and its environment remain compatible.

# Veytrona Studio 3.3.0 · UX Reset

- Compact Home, four main destinations, and optional publishing. The Task Center is accessible from the header.
- Create from a file, library item, or link, with a video preview, five quick options, and automatic review of the current batch.
- **Projects** groups montages, originals, clips, and exported MP4s. Download individual clips or a ZIP.
- Pro Editor has separate controls for framing, captions, branding, and export.
- Caption Studio has 12 rendered styles, quick settings, and presets for a channel, project, or default.
- Each job retains the Qwen3-ASR preference, device, and fallback policy. Existing model environments and Windows dependencies are reused.

# Veytrona Studio 3.2.0

- A new workspace, navigation by workflow stage, redesigned controls, and transitions that respect the system's reduced-motion preference.
- Pro Editor is available for existing and new projects, with a timeline, splitting, undo and redo, selection by speech segment, and export.
- AI clip creation follows one workflow per video. Each job records the search range, clip count, content type, aspect ratio, and caption settings.
- Caption Studio offers 12 styles, FFmpeg previews, presets, and full-video transcription. Spoken and output languages are configured separately.
- Framing follows a face through a segment and falls back to the full frame when its path is unclear.
- Qwen3-ASR setup wizard with resumable setup, preference comparison, and strict CUDA validation. Native Windows validation was still pending.

# Veytrona Studio 3.1.0 · Qwen3-ASR

- Qwen3-ASR starts with the selected engine. Strict mode stops the job if the environment, weights, or required device fails.
- Permission to fall back to Whisper is separate from permission to use the CPU after selecting CUDA.
- **System and AI** sets up an isolated 64-bit Python 3.12 runtime, PyTorch, and verified weights after confirmation. Validation uses up to 12 seconds of an imported video and displays the model and device actually used.
- Jobs retain the transcription settings recorded when queued or started.

# Veytrona Studio 3.0.0 · Clips and captions

- The workflow focuses on importing, analysis, captions, and review. The montage editor is removed from the navigation.
- Facecam detection checks multiple frames, searches the edges, and is verified with an imported video.
- Separate preset actions for saving, loading, and applying. Outro settings include an MP4 preview, palettes, text, and position controls.
- **System and AI** brings together the caption engine, AI Director, diagnostics, and performance settings. Updated colors, subtle transitions, and reduced-motion support.
- NEXUS reports when YouTube requests a sign-in and offers to open the default browser or import a local file.
- Scheduling distinguishes upload time from confirmed publication time. The local option indicates when the PC needs to stay on.
