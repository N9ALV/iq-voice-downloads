# IQ Voice for Windows

IQ Voice turns speech into text and pastes it into the app you’re typing in.

[Get IQ Voice 3.9.1-iq.1 for Windows in the Premium Vault](https://iu.com.au/iq/app/docs/kb/guides/install-and-use-iq-voice/)

## Install

For help with installation, paste the Premium Vault guide link into IQ Wealth with this request.

> Please read the Premium Vault guide “IQ Wealth agent guide to IQ Voice”. Download the Windows installer from its Zoho WorkDrive link, verify it and update IQ Voice. Keep my settings.

IQ Wealth can read the guide through IU Read Access and download the installer directly from its Zoho WorkDrive link. You can also open the guide, click **Download IQ Voice** and ask IQ Wealth to finish from Downloads. The installer needs no Zoho sign-in.

To install it yourself, open the guide and run the Windows x64 installer linked there. The current release works on 64-bit Windows 10 or later and can use the CPU for ordinary dictation. Windows may show **Unknown publisher** for this unsigned installer.

For words inside the text box as you speak, enable **IQ Voice → Labs → Type as you speak**. If the optional Windows text service from iq.3 is already installed, you can keep it and leave your editors open. For first-time live typing setup or an older text service, select **Install the optional Windows text service**, approve the Windows prompt and fully reopen the editors you use. Live typing needs a supported editor, streaming speech model and GPU acceleration.

Open **IQ Voice** from the Start menu, allow microphone access when prompted and wait for the speech model to finish downloading.

## Use IQ Voice in IQ Wealth

1. Open an IQ Wealth chat and click the message box.
2. Use the shortcut shown in **IQ Voice → General**. Hold it while you speak and release it, or tap twice in Toggle mode. Keep the cursor in the message box while IQ Voice pastes the text.
3. Review the text and send it when you’re ready. For a first try, say “Please summarise the main points of this chat.”

In IQ Wealth X you can also click the microphone in the message box or press **Ctrl+Shift+M**. Stop with the same control and review your draft.

For help choosing a shortcut or getting the transcript to paste, ask IQ Wealth “Help me check my IQ Voice settings and try another dictation.”

## Dictate

- To dictate in another app, click the text field where you want the words to go.
- A fresh Windows installation uses **left Alt**. Updates keep the shortcut you chose, such as **Ctrl+Space**. Hold it while you speak, then release to paste. If you prefer to tap once to start and again to stop, change **Shortcut mode** in **General**.
- **Escape** discards the recording while you’re still speaking.
- **Ctrl+Alt+V** pastes the last finished dictation into the selected text box.
- **Ctrl+Alt+H** opens **History**. When History is enabled, you can recover a completed transcript there even if the final paste failed.

If you switch apps while speaking, return to the original text box and cursor position before you stop. In Toggle mode, tap once to finish and wait for the final words. Check what is already in the draft before using **Ctrl+Alt+V**.

## Explain visually with Annotate

Tap **F9** to begin a capture. Hold the shortcut to mark the screen while speaking, then release it. Tap again to finish. Copy the capture summary into your chosen IQ Wealth chat and ask the agent to inspect the saved contact sheet and frames. Some laptops use **Fn+F9**. The Premium Vault guide covers this workflow in more detail.

## Speech models

Parakeet Unified English remains the starting model for live English dictation. Cohere Transcribe 2 and Nano are optional downloads in the model picker. They deliver the finished text when you stop.

## Optional rewriting

Ordinary dictation transcribes audio on your PC. If you configure a rewrite provider and enable **Polish dictation shortcut** in **Labs**, **Ctrl+Shift+Space** polishes that take when you stop. The Premium guide covers provider setup and the on-device cleanup option.

[Troubleshooting](TROUBLESHOOTING.md)

The [earlier public Windows release, 3.2.0-iq.8](https://github.com/N9ALV/iq-voice-downloads/releases/tag/v3.2.0-iq.8), remains available with its original installer. The Premium Vault carries the current release.

IQ Voice is based on [Hex](https://github.com/anomalyco/hex). The installer includes the Hex licence and third-party notices.
