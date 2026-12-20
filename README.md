# SelfTape

Rehearse a scene out loud. Import your script, choose your role, and cast the other characters from 42 English Phonon 31M voices. SelfTape listens for your cues and reads the other parts. Your script, microphone audio and generated voices stay on your device.

## Download the preview

| Platform | Download | Requirements |
| --- | --- | --- |
| Mac | [SelfTape 1.2.7 · 72.2 MB](https://github.com/eldiranym/SelfTape/releases/download/v1.2.7/SelfTape-1.2.7-arm64-preview.dmg) | Apple Silicon, macOS 15 or later |
| Windows AI Speech test | [SelfTape 0.2.7 · 65.9 MB](https://github.com/eldiranym/SelfTape/releases/download/windows-v0.2.7-preview.1/SelfTape-0.2.7-windows-x64-Setup.exe) | Windows 10 build 19041 or later, x64. Windows AI Speech requires Windows 11 24H2 or later. |
| Windows Desktop test | [SelfTape 0.2.5 · 65.7 MB](https://github.com/eldiranym/SelfTape/releases/download/windows-v0.2.5-preview.1/SelfTape-0.2.5-windows-x64-Setup.exe) | Windows 10 build 19041 or later, or Windows 11, x64 |

[Mac release notes and checksums](https://github.com/eldiranym/SelfTape/releases/tag/v1.2.7) · [Windows 0.2.7 release notes and checksums](https://github.com/eldiranym/SelfTape/releases/tag/windows-v0.2.7-preview.1)

**Already using SelfTape on Windows?** Choose **Help → Check for updates** to get 0.2.7. If your 0.2.5 or 0.2.6 voice, speech and OCR files are intact, you can also install the [app update · 15.6 MB](https://github.com/eldiranym/SelfTape/releases/download/windows-v0.2.7-preview.1/SelfTape-0.2.7-windows-x64-Update.exe).

Each full installer includes all reader voices, **Adaptive Compact** for offline English listening, and OCR for scanned scripts. You can rehearse without an account, a network connection or a separate speech download.

### Mac

Open the DMG and drag SelfTape into Applications. **This preview uses a local signing certificate and has no Apple notarization or Developer ID signature.** Review [Apple’s guidance](https://support.apple.com/en-us/102445) if macOS blocks the first launch. Tested on macOS 27.2.1.

On first launch, choose **Apple On-Device** (recommended) or **Adaptive Compact**. Apple’s option requires Speech Recognition permission. If the English model is missing on macOS 26 or later, SelfTape asks before requesting a download. Adaptive Compact needs only microphone permission.

### Windows

Run the offline Setup installer. It uses Windows’ built-in .NET Framework 4.8 or 4.8.1. **The Windows installers are not Authenticode-signed.** Windows may display an unknown-publisher warning.

#### 0.2.7 · Windows AI Speech test

This testing prerelease fixes a Windows AI Speech download failure and two problems that could prevent the recognizer from hearing your line. If setup failed on 0.2.6, update SelfTape and run setup again.

On Windows 11 24H2 or later, open **Settings → Microphone & speech**, select **Windows AI Speech (Experimental)** and choose **Set up Windows AI Speech**. Review the [Microsoft preview terms](https://www.nuget.org/packages/Microsoft.WindowsAppSDK.Runtime/2.2.2-experimental9/License) before confirming. Setup installs the Microsoft framework if missing and requests the shared speech model from Windows. Registering the updated helper requires administrator approval. When testing the microphone, pause after a line and allow up to 30 seconds for a transcript. If Windows reports the model ready but recognition stops with `0xC000001D`, choose **Adaptive Compact** for offline use. See the [testing instructions and checksums](https://github.com/eldiranym/SelfTape/releases/tag/windows-v0.2.7-preview.1).

#### 0.2.5 · Windows Desktop

Choose **Windows Desktop** (recommended) or **Adaptive Compact** in Setup. You can change your choice for all scripts at any time between rehearsals. Open **Settings → Microphone & speech → Speech recognition**, even before opening a script. Click **Test microphone**, say a line, then check which listener heard it and what words it recognized. To compare, choose **Use Adaptive Compact** after a Windows test and say the same line again.

**Windows Desktop** is the US English desktop recognizer called **Windows Experimental** in 0.2.4. Both listeners work offline. If Windows speech is unavailable, SelfTape uses the included Adaptive Compact model and tells you. Selecting a listener never starts a download. To install missing US English speech, select Windows Desktop in **Settings → Microphone & speech**, choose **Download Windows speech**, then confirm and approve the Windows administrator prompt.

## Rehearse

1. Open the sample scene or import a PDF, DOCX, Final Draft, Fountain or plain-text script.
2. Pick your role and assign a voice to each scene partner. Adjust the reading speed and pauses.
3. Choose **Self Tape** or **Memorize**, check the microphone and prepare the scene. On Mac, switch listeners under **Advanced → Speech recognition**. On Windows, use **Microphone & speech → Speech recognition** in scene setup.

**Adaptive Compact can misspell very short lines.** Changing the start time of one recorded “Hello” sometimes produced “hallao” in the transcript. SelfTape still recognized the cue in those replays.

## Updating

On Mac 1.2.1 or later, choose **Check for Updates** from the app menu. The patch from 1.2.6 is 57.8 MB. SelfTape checks for updates daily by default and asks before downloading. For a manual install, use the DMG above.

On Windows, choose **Help → Check for updates**. SelfTape checks your installed voice, speech and OCR files and offers the 15.6 MB app update if they match. If any are missing or have changed, it offers the 65.9 MB full installer. Adaptive Compact stays selected if you use it. If you used Windows Desktop in 0.2.5, Windows AI Speech replaces it. You can download optional Windows AI Speech components separately in **Settings → Microphone & speech**.

If you used **SelfTape Lite**, install SelfTape once. On startup it copies missing scripts from your Lite library and leaves the original library in place. Older voice assignments are mapped to Phonon. Expect different voices when the app regenerates the audio. Your reading speed and pauses carry over.

Each release includes SHA-256 checksums. Third-party notices and model credits are bundled with the app. Adaptive Compact was developed using [Basis Global Emotions v1, published by Basis](https://huggingface.co/datasets/basis-ai/basis-global-emotions).
