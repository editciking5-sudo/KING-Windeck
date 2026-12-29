# Installer temporary-directory compatibility fix

The guest launcher now creates and applies writable permissions to:
- the RootFS `/tmp` directory (`TMPDIR`)
- the Wine user's `C:\\users\\xuser\\AppData\\Local\\Temp` directory (`TEMP` and `TMP`)

This addresses one common cause of Inno Setup runtime errors when an installer extracts helper DLLs such as `ISKSkinUI.dll` into its temporary folder. It cannot repair a helper DLL that is missing, built for an unsupported architecture, or depends on Windows APIs not implemented by the selected Wine build. Test with the same installer after rebuilding the APK.
