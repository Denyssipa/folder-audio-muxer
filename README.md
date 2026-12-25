<img width="1850" height="1080" alt="image" src="https://github.com/user-attachments/assets/8bbb8320-d19b-4a8a-94e3-aed90c380f75" />

# folder-audio-muxer

Automatically match and mux multiple audio tracks and subtitles with corresponding videos into single multi-track `.mkv` files.

## Features

- Add multiple videos and multiple audio tracks (`.mka`, `.m4a`, `.aac`, `.mp3`, `.flac`, `.ac3`, `.dts`, …)
- Add subtitles (`.srt`, `.ass`, `.ssa`, `.vtt`, `.sup`, …)
- Auto-match tracks to videos by filename and episode number
- Support for parent folders that contain subfolders with audio tracks
- Mux with **mkvmerge** (preferred) or **FFmpeg**
- Auto-download of portable MKVToolNix and FFmpeg (no admin rights required)
- Light / Dark theme
- English / Russian interface (language and theme are saved)

## How to use

1. Download the latest release (`.exe`)
2. Run the program
3. On first launch, allow it to download `mkvmerge` / `FFmpeg` if asked
4. Add videos (files or folder)
5. Add audio tracks and/or subtitles
6. Click **Auto-match**
7. Choose an output folder
8. Click **Build all**

## Requirements

- Windows 10 / 11 (64-bit)
- Internet connection on first run (only if tools need to be downloaded)

## Notes

- Output is always `.mkv` (best container for multiple audio and subtitle tracks)
- Original video streams are kept (stream copy, no re-encoding)
- Matching works best when filenames share a common title and episode number  
  Example:  
  `Show.Name - 01 [1080p].mkv`  
  `Show.Name - 01 [Studio].mka`

## License

MIT
