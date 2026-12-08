# YouTube Caption Generator

Generate timed captions and transcripts from a YouTube video or an audio/video file, using self-contained notebooks and local speech recognition. Existing YouTube captions and paid API keys are not required.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bocaaust/youtube-caption-generator/blob/main/YouTube_Caption_Generator.ipynb)

## Choose a notebook

| Notebook | Use it for |
| --- | --- |
| [Google Colab](YouTube_Caption_Generator.ipynb) | Run in Colab with form controls, optional Google Drive checkpoints, and browser downloads. |
| [Standard Jupyter](YouTube_Caption_Generator_Jupyter.ipynb) | Run in JupyterLab or Jupyter Notebook with ordinary Python settings, local checkpoints, and result links. |

Both notebooks contain the complete application, pinned dependencies, compatibility checks, and caption-formatting tests. No additional source files are needed. The first run downloads packages and model weights.

## Google Colab

1. Click **Open in Colab** above.
2. Optionally select a GPU under **Runtime → Change runtime type**. CPU mode is supported.
3. Enter a video URL in `YOUTUBE_URL`.
4. Choose **Runtime → Run all**. Authorize Google Drive if `SAVE_TO_DRIVE=True`.
5. Download the results ZIP from the final cell.

If YouTube cannot provide the video to that runtime, select **Upload audio/video** or **Existing file path** and supply the media file.

## Standard Jupyter

Use Python **3.12 or 3.13** and install the **FFmpeg executable** so that `ffmpeg -version` works in a terminal. Linux is the verified local platform. Windows x64 and Apple Silicon macOS 14+ have untested CPU paths; Intel Macs are not supported by the current pinned ONNX Runtime package. Use the Colab version or a Linux Jupyter environment on an Intel Mac.

Download or clone this repository first. If you already have JupyterLab or Jupyter Notebook, open the Jupyter version in that environment. Otherwise, create a separate environment for Jupyter from the repository folder:

```bash
git clone https://github.com/bocaaust/youtube-caption-generator.git
cd youtube-caption-generator
python3.13 -m venv .jupyter-env
source .jupyter-env/bin/activate
python -m pip install jupyterlab
jupyter lab
```

Then:

1. Open `YouTube_Caption_Generator_Jupyter.ipynb`.
2. Set `YOUTUBE_URL`, or select the local-file source and set `MEDIA_PATH`.
3. Choose **Run → Run All Cells**.
4. Open or download the files linked in the final cell.

The notebook creates its own isolated speech-recognition environment and leaves the Jupyter kernel's installed packages unchanged. A kernel restart is not required. No Google account or Drive mount is used by the Jupyter version. `OUTPUT_DIRECTORY` defaults to `./YouTube_Captions`, and `RUNTIME_DIRECTORY` defaults to `./youtube_caption_runtime`.

## Outputs

| File | Contents |
| --- | --- |
| `captions.srt` | Numbered, timed subtitle cues for subtitle uploads and video editors. |
| `captions.vtt` | WebVTT captions for web players. |
| `transcript.txt` | Plain recognized speech without timestamps. |
| `word_timestamps.json` | Recognized words with approximate start and end times. |
| `captions.json` | Structured caption text and timing. |
| `run_info.json` | Source, model revision, settings and checkpoint information. |
| `youtube_captions.zip` | All text/data outputs and environment diagnostics. Audio and model weights are excluded. |

## Settings and resuming

- **Language:** `LANGUAGE="auto"` detects the spoken language; use a language code such as `en` or `es` to specify it.
- **Task:** `transcribe` preserves the spoken language. `translate` produces English.
- **Automatic model selection:** transcription uses `large-v3-turbo` on an NVIDIA GPU and `small` on CPU. English translation uses `large-v3` on GPU and `medium` on CPU.
- **Caption layout:** adjust line width and maximum caption duration. Captions target two lines and preserve unusually long individual words.
- **Terminology:** `INITIAL_PROMPT` can provide names or specialist terms to help recognition.
- **Checkpoints:** completed sections are saved and verified. Rerun with the same source and recognition settings to reuse them. Colab checkpoints persist across runtime resets when saved to Drive; Jupyter checkpoints persist on the local filesystem.

Changing caption layout reuses the recognized words. Changing the model, language, task, device or recognition settings starts a separate transcription run. In Colab, the default Drive folder is `MyDrive/YouTube_Captions`; in Jupyter, results default to a local `YouTube_Captions` folder.

## Compatibility and tested scope

The pinned CPU stack was installed and exercised under Python **3.12.16 and 3.13.5** on Linux. Verification covered real speech recognition, audio decoding, silence detection, word timing, caption export, overlapping sections, checkpoint reuse, corrupt-checkpoint recovery, and stale-setting guards. Each notebook includes **18 caption-formatting tests** and executable environment checks.

The GPU dependency graph was resolved, but CUDA inference was not tested during development because GPU hardware was unavailable. The notebooks run a real inference preflight on the selected model before processing new sections. The local Jupyter CUDA path is for Linux NVIDIA systems; other systems can use CPU mode when compatible wheels are available.

PyAV **16.1.0** is intentionally pinned because the tested PyAV 19.0.2 release broke faster-whisper 1.2.1's decoding API. The complete selected package versions and model revision are recorded with every run.

Live YouTube retrieval could not be verified in the development environment because that environment rejected the TLS certificate chain. Downloader integration and the local-media fallback were tested. YouTube access restrictions can also prevent individual videos from downloading; use the media-file option in that case. The notebooks process one completed video at a time and ignore URL start-time parameters.

Review generated captions before publishing, especially names, numbers, unclear speech and translated timing. This project does not identify speakers or automatically author sound-effect labels.

## Generated files

Results and checkpoints are kept out of Git by the included `.gitignore`. Result ZIPs include source titles/URLs, settings and environment diagnostics, which may include local filesystem paths. Review those diagnostics before sharing a generated archive. Keep distributed notebook execution outputs cleared when contributing changes.

## License and dependencies

Copyright © 2026 Austin Lubetkin. The code and documentation in this repository are available under the [MIT License](LICENSE). Dependencies and downloaded model weights retain their own licenses; no model weights or source media are included in this repository.

Upstream projects and documentation:

- [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [CTranslate2](https://github.com/OpenNMT/CTranslate2)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) and its [JavaScript runtime requirements](https://github.com/yt-dlp/yt-dlp/wiki/EJS)
- [Whisper model and translation guidance](https://github.com/openai/whisper)
- [FFmpeg](https://ffmpeg.org/download.html)
- [Jupyter installation](https://jupyter.org/install)
