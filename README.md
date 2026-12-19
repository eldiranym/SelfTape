# SelfTape

Rehearse a scene out loud. Import your script, choose your role, and cast the other characters from 42 English Phonon 31M voices. SelfTape listens for your cues and reads the other parts. Your script, microphone audio and generated voices stay on your device.

## Download the preview

| Platform | Download | Requirements |
| --- | --- | --- |
| Mac | [SelfTape 1.2.7 · 72.2 MB](https://github.com/eldiranym/SelfTape/releases/download/v1.2.7/SelfTape-1.2.7-arm64-preview.dmg) | Apple Silicon, macOS 15 or later |

[Mac release notes and checksums](https://github.com/eldiranym/SelfTape/releases/tag/v1.2.7) · [Previous Windows preview](https://github.com/eldiranym/SelfTape/releases/tag/windows-v0.2.3-preview.1)

SelfTape 1.2.7 for Mac combines the standard and Lite editions. The download includes all reader voices, **Adaptive Compact** for offline English listening, and OCR for scanned scripts. You can rehearse without an account, a network connection or a separate speech download.

### Mac

Open the DMG and drag SelfTape into Applications. **This preview uses a local signing certificate and has no Apple notarization or Developer ID signature.** Review [Apple’s guidance](https://support.apple.com/en-us/102445) if macOS blocks the first launch. Tested on macOS 27.2.1.

On first launch, choose **Apple On-Device** (recommended) or **Adaptive Compact**. Apple’s option requires Speech Recognition permission. If the English model is missing on macOS 26 or later, SelfTape asks before requesting a download. Adaptive Compact needs only microphone permission.

## Rehearse

1. Open the sample scene or import a PDF, DOCX, Final Draft, Fountain or plain-text script.
2. Pick your role and assign a voice to each scene partner. Adjust the reading speed and pauses.
3. Choose **Self Tape** or **Memorize**, check the microphone and prepare the scene. Use **Advanced → Speech recognition** to change listeners.

## Updating

On Mac 1.2.1 or later, choose **Check for Updates** from the app menu. The patch from 1.2.6 is 57.8 MB. SelfTape checks for updates daily by default and asks before downloading. For a manual install, use the DMG above.

If you used **SelfTape Lite**, install SelfTape once. On startup it copies missing scripts from your Lite library and leaves the original library in place. Older voice assignments are mapped to Phonon. Expect different voices when the app regenerates the audio. Your reading speed and pauses carry over.

Each release includes SHA-256 checksums. Third-party notices and model credits are bundled with the app. Adaptive Compact was developed using [Basis Global Emotions v1, published by Basis](https://huggingface.co/datasets/basis-ai/basis-global-emotions).
