# Troubleshooting IQ Voice

## IQ Wealth says it cannot download the installer

Open the [IQ Voice setup guide](https://iu.com.au/iq/app/docs/kb/guides/install-and-use-iq-voice/) in the browser you use for IU and choose **Download IQ Voice**. IQ Wealth can do this through a connected, signed-in IQ Browser using its download tool. If you download it yourself, tell IQ Wealth “The installer is in Downloads. Please verify it and update IQ Voice.” If the signed-in browser still refuses the download, keep the exact message for support.

## The shortcut does nothing

Open IQ Voice from Start or the notification area. Check that it is listening and that the speech model has finished downloading. In **General**, check the shortcut and **Shortcut mode**. If the key combination is already used in another app, try a different shortcut.

## The microphone hears nothing

Search Windows Settings for **Microphone privacy settings** and allow desktop apps to use the microphone. Then open IQ Voice and choose your input under **General → Microphone**. Try speaking near the microphone and check for the recording indicator.

## The recording finishes without pasting

Check the draft for words that have already appeared. Click where the text should go, then press **Ctrl+Alt+V** to paste the latest finished dictation. If History is enabled, press **Ctrl+Alt+H** to find the retained transcript, including when its final paste failed. You can also open **History** from the IQ Voice tray menu.

## Words only appear after I stop

For live words inside an editor, enable **IQ Voice → Labs → Type as you speak**. The iq.3 Windows text service also works with iq.5. If you need to install the service or update an older one, select **Install the optional Windows text service** during setup, save any drafts and fully reopen the editors you dictate into. **Labs → Live text** controls the separate preview beside the recording animation.

Check **General → Advanced → Dictation → Speech engine** for the engine actually in use. Ordinary dictation works on CPU. Live typing needs GPU acceleration and a streaming model. For a first test, keep the cursor in the same text box until the finished words appear. If you switch apps while speaking, return to that box before stopping.

## Setup asks for Vulkan

The current [Premium Windows installer](https://iu.com.au/iq/app/docs/kb/guides/install-and-use-iq-voice/) supports ordinary dictation on CPU. The older public iq.8 installer requires Vulkan. To enable GPU acceleration, use a compatible driver from your computer or graphics manufacturer.
