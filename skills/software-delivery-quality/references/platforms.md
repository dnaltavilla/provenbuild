# Compatibility between systems and devices

Decide at the beginning which systems, versions and processors are supported and write it in the project. Check only those.

## During the project
- **Paths:** use the functions of the language, not separators written by hand. Watch out for spaces, accents, long paths, and upper and lower case (it matters on Linux, usually not on Windows and macOS).
- **Data folders:** those intended by each system, never the program's folder. Also check synchronised folders, such as OneDrive.
- **Files:** declared UTF-8 encoding, line endings, open files which Windows does not allow to be deleted or replaced.
- **Permissions:** writing, network and firewall, microphone, camera, screen recording, control of other programs. On macOS and Android they have to be requested and can be refused: test the refusal too.
- **Native components:** do they exist for every system and processor (Intel and ARM)? Are they included in what is delivered?
- **External programs:** the same application can behave or be controlled differently, or not be there.
- **Windows and screens:** zoom, several screens with different zoom, a screen disconnected during use, full screen, light and dark theme, missing fonts.
- **Keyboard:** Ctrl and Cmd, shortcuts already used by the system.

If a feature is not possible on a system, say so at once, and in the program show why it is missing instead of a control that does nothing.

## Before delivery, for every system
1. Build on that system, also with an online build service.
2. Start the final product, not the source code.
3. Test the setup, the first start, the update and the removal.
4. Check the warnings for unsigned programs and explain to the user how to proceed.
5. Go through at least the main path.

In the report use one line per system, distinguishing built, started, really used and not tested. "It builds on macOS" does not mean "it works on macOS".
