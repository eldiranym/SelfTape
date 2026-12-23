# SelfTape

Rehearse a scene out loud. Import your script, choose your role, and cast the other characters from 42 English Phonon 31M voices. SelfTape listens for your cues and reads the other parts. Your script, microphone audio and generated voices stay on your device.

## Download the preview

| Platform | Download | Requirements |
| --- | --- | --- |
| Mac | [SelfTape 1.2.9 · 83.1 MB](https://github.com/eldiranym/SelfTape/releases/download/v1.2.9/SelfTape-1.2.9-arm64-preview.dmg) | Apple Silicon, macOS 15 or later |
| Windows | [SelfTape 0.2.8 · 65.9 MB](https://github.com/eldiranym/SelfTape/releases/download/windows-v0.2.8-preview.1/SelfTape-0.2.8-windows-x64-Setup.exe) | Windows 10 build 19041 or later, x64. Includes Adaptive Compact. |

[Mac release notes and checksums](https://github.com/eldiranym/SelfTape/releases/tag/v1.2.9) · [Windows 0.2.8 release notes and checksums](https://github.com/eldiranym/SelfTape/releases/tag/windows-v0.2.8-preview.1)

**Already using SelfTape on Windows?** Choose **Help → Check for updates**. With matching voice, speech and OCR data from 0.2.5 through 0.2.7, you can also install the [app update · 15.7 MB](https://github.com/eldiranym/SelfTape/releases/download/windows-v0.2.8-preview.1/SelfTape-0.2.8-windows-x64-Update.exe).

Each full installer includes all reader voices, an offline English listener and OCR for scanned scripts. You can rehearse without an account, a network connection or a separate speech download.

### Mac

Open the DMG and drag SelfTape into Applications. **This preview uses a local signing certificate and has no Apple notarization or Developer ID signature.** Review [Apple’s guidance](https://support.apple.com/en-us/102445) if macOS blocks the first launch. Tested on macOS 27.3.1.

On first launch, choose **Apple On-Device** (recommended) or **SelfTape VoxNexus 480 ms**. Apple’s option requires Speech Recognition permission. If the English model is missing on macOS 26 or later, SelfTape asks before requesting a download. VoxNexus needs only microphone permission. Upgrading from Adaptive Compact selects VoxNexus automatically.

Click the microphone in the header or press **⌘,** to change listeners. During a take, SelfTape pauses on your current line. Choose **Done**, wait for the microphone to reconnect, then press **Resume**.

### Windows

Run the offline Setup installer. It uses Windows’ built-in .NET Framework 4.8 or 4.8.1. **The Windows installers are not Authenticode-signed.** Windows may display an unknown-publisher warning.

#### 0.2.8 · Adaptive Compact recommended

**Adaptive Compact** is the default for new installations. It listens offline in English as soon as you install SelfTape. Upgrades keep your Adaptive Compact or Windows AI Speech selection. If you used Windows Desktop in 0.2.5, that setting now selects Windows AI Speech. To change it, open **Settings → Microphone & speech** and select **Adaptive Compact**. Click **Test microphone** and say a line to see the words it heard.

**Windows AI Speech (Experimental)** remains optional for testing on compatible Windows 11 24H2 or later devices. To try it, select it in **Settings → Microphone & speech** and choose **Set up Windows AI Speech** if prompted. Review the [Microsoft preview terms](https://www.nuget.org/packages/Microsoft.WindowsAppSDK.Runtime/2.2.2-experimental9/License) before confirming. First registration requires administrator approval. Switching listeners never starts a download. See the [Windows release notes](https://github.com/eldiranym/SelfTape/releases/tag/windows-v0.2.8-preview.1) for known issues.

## Rehearse

1. Open the sample scene or import a PDF, DOCX, Final Draft, Fountain or plain-text script.
2. Pick your role and assign a voice to each scene partner. Adjust the reading speed and pauses.
3. Choose **Self Tape** or **Memorize**, check the microphone and prepare the scene. On Mac, switch listeners under **Advanced → Speech recognition**. On Windows, use **Settings → Microphone & speech**.

For overlapping dialogue, open the script editor and set **Overlap previous line** on the second speaker. Choose a word in the first line or a timing preset. **Script** and **Focus** show both lines side by side in Self Tape. Memorize stays sequential.

**On Windows 0.2.8, Adaptive Compact can misspell very short lines.** During testing, the same recording of “Hello” sometimes came back as “hallao” on Windows. Test short cues with your microphone before a take.

## Updating

On Mac 1.2.1 or later, choose **Check for Updates** from the app menu. The patch from 1.2.8 is 19.7 MB. SelfTape checks for updates daily by default and asks before downloading. For a manual install, use the DMG above.

On Windows, choose **Help → Check for updates**. SelfTape checks the installed voice, speech and OCR data. If they match, it offers the 15.7 MB app update. Missing or changed files require the 65.9 MB full installer.

If you used **SelfTape Lite**, install SelfTape once. On startup it copies missing scripts from your Lite library and leaves the original library in place. Older voice assignments are mapped to Phonon. Expect different voices when the app regenerates the audio. Your reading speed and pauses carry over.

Each release includes SHA-256 checksums. Third-party notices and model credits are bundled with the app. Windows 0.2.8 uses Adaptive Compact, developed using [Basis Global Emotions v1, published by Basis](https://huggingface.co/datasets/basis-ai/basis-global-emotions).

**Powered by VoxNexus.** The Mac app includes the modified SelfTape-VoxNexus-480ms model. Commercial integrators and redistributors should review the [ASR license](https://huggingface.co/voxnexusai/VoxNexus-ASR-en-24M-v1/blob/4e25a9508c73841d9cf364dc3e807095a3cc2410/LICENSE) and [register before distribution](https://www.voxnexus.ai/community-license/register).
