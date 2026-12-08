# YouTube Caption Generator

Make a first draft of timed captions for a YouTube video or your own video file. Captions help deaf and hard of hearing viewers follow speech and important sounds. They also help people watching without sound. Review the draft before sharing it. [Why captions matter](https://www.w3.org/WAI/media/av/captions/).

**The easiest option is Google Colab:** open the notebook in your browser, provide a video, and run it. You do not need to install software on your computer, write code, buy an API key, or already have YouTube captions.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bocaaust/youtube-caption-generator/blob/main/YouTube_Caption_Generator.ipynb)

## 1. Generate your caption file

A **notebook** is a page with instructions and runnable boxes called **cells**. A cell's triangular play button runs that box; **Run all** runs the whole page in order.

1. Click **Open in Colab** above. Sign in to Google if prompted.
2. In **1. Settings**, leave **SOURCE** as **YouTube URL** and paste your video's link into **YOUTUBE_URL**. To use your own MP4 or other audio/video file instead, choose **Upload audio/video**; a file picker appears when you run the notebook.
3. Leave the language defaults: **Auto detect**, **MIXED_LANGUAGE_VIDEO** checked, **LANGUAGE_OVERRIDE** empty, and **TASK** set to **transcribe**. These create captions in the languages being spoken.
4. Optionally choose a GPU in **Runtime → Change runtime type** for faster processing. CPU mode also works.
5. Choose **Runtime → Run all**. If **SAVE_TO_DRIVE** is checked, authorize Google Drive when asked so completed work survives a disconnected session. You can uncheck it before running if you do not want Drive saving.
6. Wait for setup and transcription to finish. The first run downloads the speech model and packages. Longer videos take longer; progress appears below the cells.
7. The final cell downloads **captions.srt**. If needed, select **SRT captions** in **DOWNLOAD_FILE** and press that final cell's play button again.

If YouTube refuses the download, switch **SOURCE** to **Upload audio/video**, select your own copy, and run all again. You can also use **Existing file path** for a file already in Drive.

**The SRT is a small text file containing captions and their times.** The notebook creates this file; it does not upload captions to YouTube or change your video.

Want all the results? Choose **ZIP — all results** in the last cell and run that cell again. On [Windows](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/zip-and-unzip-files), right-click the downloaded ZIP and choose **Extract All**. On [Mac](https://support.apple.com/guide/mac-help/zip-and-unzip-files-and-folders-on-mac-mchlp2528/mac), double-click it. Open the extracted folder to find the SRT and other files.

## 2. Check the captions

Watch the video with its captions before publishing. Correct misheard words, names, numbers, missing speech, and lines that appear too early or late. Check that the text is readable and does not hide important information.

The notebook transcribes speech. Add speaker labels where a change of speaker would otherwise be unclear, and useful sound descriptions such as **[door closes]** or **[laughter]** when those sounds matter to understanding the video. It does not identify speakers or add those descriptions automatically. [W3C guidance on reviewing captions](https://www.w3.org/WAI/media/av/captions/).

For YouTube, you can make these corrections in its caption editor after uploading the SRT. If editing the file directly, use a plain-text editor, retain its numbering and time lines, and save as **UTF-8** to preserve accents and other writing systems. [YouTube caption-file guidance](https://support.google.com/youtube/answer/2734698?hl=en).

## 3. Add the captions to YouTube

For a video on a channel you manage, open [YouTube Studio](https://studio.youtube.com/) in a desktop browser:

1. Select **Subtitles** in the left menu and choose the video.
2. Use the video's existing language row, or select **ADD LANGUAGE** if that language is missing. Under **Subtitles**, choose **ADD** for a new track. If captions already exist, choose **Edit** to update them.
3. For a new track, choose **Upload file → With timing → Continue**, then select **captions.srt**. The file already includes timing; **With timing** keeps it.
4. Select **Save** to save the uploaded track. [Official upload instructions](https://support.google.com/youtube/answer/2734796?hl=en).
5. Use **Edit** for that track to review the text and timing. Adjust a line's time boxes, or choose **Edit timings** if they are hidden. Finish with **Publish**. [Official editing instructions](https://support.google.com/youtube/answer/2734705?hl=en).
6. Play the published video and turn on **CC** to check the result.

Use the same version of the video you processed. Trimming or rearranging it afterward changes the timing. The notebook processes the whole video, even if its URL includes a start time.

These are **closed captions**: viewers can turn them on or off. On YouTube, viewers can also adjust their appearance, including size and color. Other players offer this when supported. [YouTube caption controls](https://support.google.com/youtube/answer/100078?hl=en&co=GENIE.Platform%3DDesktop).

## Other platforms and permanently visible captions

If your hosting platform accepts **SRT** or **VTT**, open that video's caption/subtitle settings, choose its caption-file import option, select the matching file, and review playback. The menu names depend on the platform.

To make captions permanently visible in a new video file, use a video editor that supports subtitle import and rendering: import the original video, import the SRT as a subtitle track, correct and style it, then export with subtitles **burned into the image**. Check the exported video. These are **open captions** and cannot be switched off; the notebook does not render them into a video. [Open and closed caption definitions](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html).

Captions cover the audio. For viewers who cannot see important visuals, also explain key actions, charts, or on-screen instructions aloud, or provide an appropriately described version. You may share the transcript as a reading alternative and add useful visual descriptions. Captions alone do not make every part of a video accessible. [W3C guidance on visual descriptions](https://www.w3.org/WAI/media/av/description/).

## Languages: the defaults usually need no changes

- **Automatic detection:** leave **LANGUAGE** at **Auto detect** and **LANGUAGE_OVERRIDE** empty.
- **More than one language:** keep **MIXED_LANGUAGE_VIDEO** checked. The recognizer checks language again in audio windows of up to about 30 seconds. It may miss rapid switches within a window, so review mixed-language passages. The displayed language labels describe initial detections for saved sections, not every language in the video.
- **Wrong language detected:** choose the actual spoken language in **LANGUAGE**. For a language not shown in the menu, enter its name or code, such as `Spanish` or `es`, in **LANGUAGE_OVERRIDE**. An explicit language choice turns off mixed-language detection. Check **SHOW_SUPPORTED_LANGUAGES** and run all again to see the language list.
- **Keep the spoken languages:** leave **TASK** at **transcribe**. The output preserves recognized accents and writing systems, including non-Latin text.
- **One caption track:** when a video switches languages, the SRT keeps the recognized languages together in the same caption track.
- **Cantonese:** choose **large-v3** or **large-v3-turbo** under **MODEL** for Cantonese transcription. The CPU's automatic **small** model does not support it; the notebook will ask you to change models if needed.
- **English translation:** **TASK=translate** produces English captions only. Automatic model selection chooses a translation-capable model. [Whisper language and translation guidance](https://github.com/openai/whisper/blob/main/README.md).

To offer both original-language and English captions, download the first SRT, change **TASK** to **translate**, and run all again. Save the new SRT with a different filename, then add it as an **English** caption track in YouTube Studio. Review the translation before publishing.

Recognition quality varies by language and recording. Overlapping voices, music, and unclear speech may need extra corrections.

## Files and resuming

| File | What it is for |
| --- | --- |
| `captions.srt` | Adding timed captions to YouTube or a compatible editor. |
| `captions.vtt` | Caption import for web players that accept WebVTT. |
| `transcript.txt` | Reading the recognized speech without timestamps. |
| `word_timestamps.json`, `captions.json` | Timing data for software or further editing. |
| `run_info.json`, `environment/` | Model, settings, and diagnostic information. |
| `youtube_captions.zip` | All text/data outputs; no source audio or model weights. |

If disconnected, reopen the notebook and run all with the same source and settings. Drive-saved sections are reused from `MyDrive/YouTube_Captions`. Without Drive, work survives only while that Colab runtime's files remain. Changing caption layout reuses recognized words; changing recognition settings starts a separate run.

## Run on your own computer with Jupyter

<details>
<summary>Local installation and platform support</summary>

Use [the Jupyter notebook](YouTube_Caption_Generator_Jupyter.ipynb) with Python **3.12 or 3.13** and the [FFmpeg executable](https://ffmpeg.org/download.html). Linux is verified. Windows x64 and Apple Silicon macOS 14+ have untested CPU paths. The pinned ONNX Runtime package does not support Intel Macs; use Colab or Linux there. Local GPU use requires Linux and an NVIDIA GPU.

For Linux, from a terminal:

```bash
git clone https://github.com/bocaaust/youtube-caption-generator.git
cd youtube-caption-generator
python3.13 -m venv .jupyter-env
source .jupyter-env/bin/activate
python -m pip install jupyterlab
jupyter lab
```

Open `YouTube_Caption_Generator_Jupyter.ipynb`, enter the URL or local file path, and choose **Run → Run All Cells**. The last cell links to the result files. No Drive mount is used. Results default to `./YouTube_Captions`; the private application environment defaults to `./youtube_caption_runtime`.

Both notebooks contain their application and tests. Setup keeps their speech-recognition packages separate from the notebook kernel; a restart is unnecessary. [Jupyter installation guidance](https://jupyter.org/install).

</details>

<details>
<summary>Compatibility, verification, and diagnostic files</summary>

The pinned CPU stack was exercised on Linux with Python **3.12.16 and 3.13.5**, including real speech recognition, audio decoding, timing, caption export, checkpoint reuse and recovery. Caption-formatting tests and environment checks run before transcription.

GPU dependencies were resolved, but development had no GPU for CUDA inference testing. Each notebook tests the selected model on its actual runtime before transcribing new sections. PyAV **16.1.0** is pinned because the tested 19.0.2 release broke faster-whisper 1.2.1's decoding API.

Live YouTube retrieval was attempted but the development environment rejected its TLS certificate chain; downloader integration and local-media processing were tested. Some videos may also be unavailable to a Colab download. Use your media file when needed.

The default generated folders are excluded from Git. Result ZIPs contain source titles/URLs, settings, and diagnostics that may include local paths; review these before sharing an archive. Clear notebook execution outputs before contributing.

</details>

## License

Copyright © 2026 Austin Lubetkin. Repository code and documentation use the [MIT License](LICENSE). Dependencies and model weights retain their own licenses. This repository includes no source media or model weights.

Built with [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [CTranslate2](https://github.com/OpenNMT/CTranslate2), and [yt-dlp](https://github.com/yt-dlp/yt-dlp). See [yt-dlp's JavaScript runtime guidance](https://github.com/yt-dlp/yt-dlp/wiki/EJS) for downloader details.
