# IQ Voice for Windows

IQ Voice turns speech into text and pastes it into the app you’re typing in.

[Download IQ Voice 3.5.2-iq.5 for Windows x64](https://iu.com.au/vault/files/premium/shared-files/download/IQ%20Wealth/IQ%20Wealth%20Supporting%20Files/iq-voice-setup-3.5.2-iq.5-user-windows-x64.exe) · [Premium Vault setup and use guide](https://iu.com.au/iq/app/docs/kb/guides/install-and-use-iq-voice/)

## Install

For help with installation, paste the Premium Vault guide link into IQ Wealth with this request.

> Please update IQ Voice using my signed-in browser. If the installer is already in Downloads, verify it and install it. Keep my settings and help me try one dictation.

IQ Wealth can use its connected IQ Browser to download the installer through your Premium IU session. If its web request opens a sign-in page, open the download link in the browser you use for IU. Once the file is in Downloads, ask IQ Wealth to finish the installation. The exact filename is `iq-voice-setup-3.5.2-iq.5-user-windows-x64.exe` (33,650,778 bytes, SHA-256 `68D6736572CB2EAE85AAA114875DF1E65ED408F809B6BC9F358232DC5F3650FE`).

To install it yourself, open the guide and run the Windows x64 installer linked there. The current release works on 64-bit Windows 10 or later and can use the CPU for ordinary dictation. Windows may show **Unknown publisher** for this unsigned installer.

For words inside the text box as you speak, enable **IQ Voice → Labs → Type as you speak**. If the optional Windows text service from iq.3 is already installed, you can keep it and leave your editors open. For first-time live typing setup or an older text service, select **Install the optional Windows text service**, approve the Windows prompt and fully reopen the editors you use. Live typing needs a supported editor, streaming speech model and GPU acceleration.

Open **IQ Voice** from the Start menu, allow microphone access when prompted and wait for the speech model to finish downloading.

## Use IQ Voice in IQ Wealth

1. Open an IQ Wealth chat and click the message box.
2. Hold **Ctrl+Space** while you speak, then release it. Keep the cursor in the message box while IQ Voice pastes the text.
3. Review the text and send it when you’re ready. For a first try, say “Please summarise the main points of this chat.”

For help choosing a shortcut or getting the transcript to paste, ask IQ Wealth “Help me check my IQ Voice settings and try another dictation.”

## Dictate

- To dictate in another app, click the text field where you want the words to go.
- **Ctrl+Space** by default. Hold it while you speak, then release to paste. If you prefer to tap once to start and again to stop, change **Shortcut mode** in **General**.
- **Escape** discards the recording while you’re still speaking.
- **Ctrl+Alt+V** pastes the last finished dictation into the selected text box.
- **Ctrl+Alt+H** opens **History**. When History is enabled, you can recover a completed transcript there even if the final paste failed.

If you switch apps while speaking, return to the original text box and cursor position before you stop. In Toggle mode, tap once to finish and wait for the final words. Check what is already in the draft before using **Ctrl+Alt+V**.

## Optional rewriting

Ordinary dictation transcribes audio on your PC. If you configure a rewrite provider and enable **Polish dictation shortcut** in **Labs**, **Ctrl+Shift+Space** polishes that take when you stop. The Premium guide covers provider setup and the on-device cleanup option.

[Troubleshooting](TROUBLESHOOTING.md)

The [earlier public Windows release, 3.2.0-iq.8](https://github.com/N9ALV/iq-voice-downloads/releases/tag/v3.2.0-iq.8), remains available with its original installer. The Premium Vault carries the current release.

IQ Voice is based on [Hex](https://github.com/anomalyco/hex). The installer includes the Hex licence and third-party notices.
