# MiniKeyboard

Configure six keys and a rotary dial on the **SIDE-KEYBOARD (USB 0816:246F)** directly from Windows 11. MiniKeyboard reads the active profile and checks each change by reading it back from the keypad.

**[Download MiniKeyboard.exe](https://github.com/anejsobann/MiniKeyboard/releases/latest/download/MiniKeyboard.exe)** · [Release notes](https://github.com/anejsobann/MiniKeyboard/releases) · [Report an issue](https://github.com/anejsobann/MiniKeyboard/issues)

Run the executable directly. No installer is required. The executable is unsigned. The automatic source archives contain documentation and screenshots only.

![MiniKeyboard with six programmable keys, a rotary dial, a microphone control and an English and Slovenian language switch](docs/overview.png)

## Get started

1. Connect one supported keypad and close any other keypad configurators.
2. Launch MiniKeyboard.exe. Choose **EN** for English or **SL** for Slovenian. The app remembers your choice on this PC.
3. Check the connection indicator and profile number. Click a key, the dial press or either rotation direction.
4. Choose an action. Try **Calculator** first, then click **Write to USB** and press the physical key.

**Test** runs the selected action immediately, including Lock Windows. **Restore key** uses the first local backup for that key and profile. After changing profiles on the device, click **Refresh USB**.

## Mute your microphone

Click the microphone button at the bottom right to mute or unmute the default Windows recording device. The button shows the state after each click. To use a physical key, select **Toggle mic** and click **Write to USB**. Keep the app running for this shortcut.

![Action menu with Toggle mic highlighted and a single checkmark beside the selected Open website action](docs/website.png)

The checkmark identifies the selected action. Moving the pointer highlights a row without changing the selection. Both images show a sample profile.

## Which actions need the app?

| Action | Runs on |
| --- | --- |
| Keyboard shortcuts, playback, volume and track controls | Keypad |
| Programs, websites, Calculator and Notepad | MiniKeyboard |
| Microphone, display power and Windows lock | MiniKeyboard |
| Lighting on compatible ASUS Aura devices | MiniKeyboard with ASUS Aura SDK |

For Windows actions, leave MiniKeyboard open or minimize it to the system tray. **Start when I sign in to Windows** is optional. The app uses global shortcuts Ctrl + Alt + Shift + 1 through 9. The same combinations on another keyboard also trigger these actions. An exclamation mark indicates a shortcut conflict.

## Compatibility

- Only the main layer of the active profile on model 0816:246F is supported. Similar-looking keypads may use different protocols.
- App settings and key backups stay in your Windows user profile. Configure Windows actions separately on each PC.
- [ASUS Aura SDK](https://www.asus.com/microsite/aurareadydevportal/tutorial_python.html) and LightingService are optional. The lighting toggle affects all detected Aura devices and leaves BIOS settings unchanged. Hardware compatibility has not been verified on every controller.
