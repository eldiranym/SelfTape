# SelfTape

Rehearse a scene out loud. Import your script, choose your role, and cast the other characters from 42 English Phonon 31M voices. SelfTape listens for your cues and reads the other parts. Your script, microphone audio and generated voices stay on your device.

## Download the preview

| Platform | Download | Requirements |
| --- | --- | --- |
| Mac | [SelfTape 1.2.9 · 83.1 MB](https://github.com/eldiranym/SelfTape/releases/download/v1.2.9/SelfTape-1.2.9-arm64-preview.dmg) | Apple Silicon, macOS 15 or later |
| Windows | [SelfTape 0.2.10 · 79.7 MB](https://github.com/eldiranym/SelfTape/releases/download/windows-v0.2.10-preview.1/SelfTape-0.2.10-windows-x64-Setup.exe) | Windows 10 build 19041 or later, x64. Includes SelfTape VoxNexus 480 ms. |

[Mac release notes and checksums](https://github.com/eldiranym/SelfTape/releases/tag/v1.2.9) · [Windows 0.2.10 release notes and checksums](https://github.com/eldiranym/SelfTape/releases/tag/windows-v0.2.10-preview.1)

**Already using SelfTape on Windows?** Choose **Help → Check for updates**. On a compatible 0.2.9 installation, the [8.45 MB patch](https://github.com/eldiranym/SelfTape/releases/download/windows-v0.2.10-preview.1/SelfTape-0.2.10-windows-x64-Patch.exe) adds support for smaller binary updates and keeps the existing speech model, voices and OCR data.

Each full installer includes all reader voices, an offline English listener and OCR for scanned scripts. You can rehearse without an account, a network connection or a separate speech download.

### Mac

Open the DMG and drag SelfTape into Applications. **This preview uses a local signing certificate and has no Apple notarization or Developer ID signature.** Review [Apple’s guidance](https://support.apple.com/en-us/102445) if macOS blocks the first launch. Tested on macOS 27.3.1.

On first launch, choose **Apple On-Device** (recommended) or **SelfTape VoxNexus 480 ms**. Apple’s option requires Speech Recognition permission. If the English model is missing on macOS 26 or later, SelfTape asks before requesting a download. VoxNexus needs only microphone permission. Upgrading from Adaptive Compact selects VoxNexus automatically.

Click the microphone in the header or press **⌘,** to change listeners. During a take, SelfTape pauses on your current line. Choose **Done**, wait for the microphone to reconnect, then press **Resume**.

### Windows

Run the offline Setup installer. It uses Windows’ built-in .NET Framework 4.8 or 4.8.1. **The Windows installers are not Authenticode-signed.** Windows may display an unknown-publisher warning.

**SelfTape VoxNexus 480 ms** is the default for new installations. Upgrading from Adaptive Compact selects VoxNexus automatically. If you chose Windows AI Speech, that choice stays in place. To try the offline model, open **Settings → Microphone & speech**, select **SelfTape VoxNexus 480 ms** and click **Test microphone**. Say a line to see what SelfTape heard.

The upgrade from 0.2.9 to 0.2.10 and recorded speech tests passed under emulation. Installation, launch and live microphone input still need testing on Windows hardware.

**Windows AI Speech (Experimental)** remains optional for testing on compatible Windows 11 24H2 or later devices. To try it, select it in **Settings → Microphone & speech** and choose **Set up Windows AI Speech** if prompted. Review the [Microsoft preview terms](https://www.nuget.org/packages/Microsoft.WindowsAppSDK.Runtime/2.2.2-experimental9/License) before confirming. First registration requires administrator approval. Switching listeners never starts a download. See the [Windows release notes](https://github.com/eldiranym/SelfTape/releases/tag/windows-v0.2.10-preview.1) for known issues.

## Rehearse

1. Open the sample scene or import a PDF, DOCX, Final Draft, Fountain or plain-text script.
2. Pick your role and assign a voice to each scene partner. Adjust the reading speed and pauses.
3. Choose **Self Tape** or **Memorize**, check the microphone and prepare the scene. On Mac, switch listeners under **Advanced → Speech recognition**. On Windows, use **Settings → Microphone & speech**.

For overlapping dialogue, open the script editor and set **Overlap previous line** on the second speaker. Choose a word in the first line or a timing preset. **Script** and **Focus** show both lines side by side in Self Tape. Memorize stays sequential.

Test short cues with your microphone before a take. On both platforms, you can change listeners during rehearsal and resume on the same line.

## Updating

On Mac 1.2.1 or later, choose **Check for Updates** from the app menu. The patch from 1.2.8 is 19.7 MB. SelfTape checks for updates daily by default and asks before downloading. For a manual install, use the DMG above.

On Windows, choose **Help → Check for updates**. Starting with 0.2.10, SelfTape can download just the changed parts of files for future compatible releases. If your files are missing or incompatible, use the 79.7 MB full installer. The 19.5 MB app-only download requires matching 0.2.9 model data.

If you used **SelfTape Lite**, install SelfTape once. On startup it copies missing scripts from your Lite library and leaves the original library in place. Older voice assignments are mapped to Phonon. Expect different voices when the app regenerates the audio. Your reading speed and pauses carry over.

Each release includes SHA-256 checksums. Third-party notices and model credits are bundled with the app.

**Powered by VoxNexus.** Both apps include the modified SelfTape-VoxNexus-480ms model. Commercial integrators and redistributors should review the [ASR license](https://huggingface.co/voxnexusai/VoxNexus-ASR-en-24M-v1/blob/4e25a9508c73841d9cf364dc3e807095a3cc2410/LICENSE) and [register before distribution](https://www.voxnexus.ai/community-license/register).
