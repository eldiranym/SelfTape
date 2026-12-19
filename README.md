# SelfTape

Rehearse a scene out loud. Import your script, choose your role, and cast the other characters from 42 English Phonon 31M voices. SelfTape listens for your cues and reads the other parts. Your script, microphone audio and generated voices stay on your device.

## Download the preview

| Platform | Download | Requirements |
| --- | --- | --- |
| Mac | [SelfTape 1.2.7 · 72.2 MB](https://github.com/eldiranym/SelfTape/releases/download/v1.2.7/SelfTape-1.2.7-arm64-preview.dmg) | Apple Silicon, macOS 15 or later |
| Windows | [SelfTape 0.2.5 · 65.7 MB](https://github.com/eldiranym/SelfTape/releases/download/windows-v0.2.5-preview.1/SelfTape-0.2.5-windows-x64-Setup.exe) | Windows 10 build 19041 or later, or Windows 11, x64 |

[Mac release notes and checksums](https://github.com/eldiranym/SelfTape/releases/tag/v1.2.7) · [Windows release notes and checksums](https://github.com/eldiranym/SelfTape/releases/tag/windows-v0.2.5-preview.1)

Each platform now has one edition. Both downloads include all reader voices, **Adaptive Compact** for offline English listening, and OCR for scanned scripts. You can rehearse without an account, a network connection or a separate speech download.

### Mac

Open the DMG and drag SelfTape into Applications. **This preview uses a local signing certificate and has no Apple notarization or Developer ID signature.** Review [Apple’s guidance](https://support.apple.com/en-us/102445) if macOS blocks the first launch. Tested on macOS 27.2.1.

On first launch, choose **Apple On-Device** (recommended) or **Adaptive Compact**. Apple’s option requires Speech Recognition permission. If the English model is missing on macOS 26 or later, SelfTape asks before requesting a download. Adaptive Compact needs only microphone permission.

### Windows

Run the offline Setup installer. It uses Windows’ built-in .NET Framework 4.8 or 4.8.1. **This preview is not Authenticode-signed.** Windows may display an unknown-publisher warning.

Choose **Windows Desktop** (recommended) or **Adaptive Compact** in Setup. You can change your choice for all scripts at any time between rehearsals. Open **Settings → Microphone & speech → Speech recognition**, even before opening a script. Click **Test microphone**, say a line, then check which listener heard it and what words it recognized. To compare, choose **Use Adaptive Compact** after a Windows test and say the same line again.

**Windows Desktop** is the US English desktop recognizer called **Windows Experimental** in 0.2.4. Both listeners work offline. If Windows speech is unavailable, SelfTape uses the included Adaptive Compact model and tells you. Selecting a listener never starts a download. To install missing US English speech, select Windows Desktop in **Settings → Microphone & speech**, choose **Download Windows speech**, then confirm and approve the Windows administrator prompt.

## Rehearse

1. Open the sample scene or import a PDF, DOCX, Final Draft, Fountain or plain-text script.
2. Pick your role and assign a voice to each scene partner. Adjust the reading speed and pauses.
3. Choose **Self Tape** or **Memorize**, check the microphone and prepare the scene. On Mac, switch listeners under **Advanced → Speech recognition**. On Windows, use **Microphone & speech → Speech recognition** in scene setup.

**Adaptive Compact can misspell very short lines.** Changing the start time of one recorded “Hello” sometimes produced “hallao” in the transcript. SelfTape still recognized the cue in those replays.

## Updating

On Mac 1.2.1 or later, choose **Check for Updates** from the app menu. The patch from 1.2.6 is 57.8 MB. SelfTape checks for updates daily by default and asks before downloading. For a manual install, use the DMG above.

On Windows, choose **Help → Check for updates**. A matching 0.2.4 installation needs only the 15.6 MB app update. If your voice, listening or OCR files differ, SelfTape offers the full installer. Your listening preference carries over. For a manual install, use Setup above.

If you used **SelfTape Lite**, install SelfTape once. On startup it copies missing scripts from your Lite library and leaves the original library in place. Older voice assignments are mapped to Phonon. Expect different voices when the app regenerates the audio. Your reading speed and pauses carry over.

Each release includes SHA-256 checksums. Third-party notices and model credits are bundled with the app. Adaptive Compact was developed using [Basis Global Emotions v1, published by Basis](https://huggingface.co/datasets/basis-ai/basis-global-emotions).
