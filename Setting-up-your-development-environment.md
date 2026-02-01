You'll need:
- [Godot 4.5.1](https://godotengine.org/download/archive/4.5.1-stable)
- [Godot RE Tools](https://github.com/GDRETools/gdsdecomp/releases)
- A steam install of Ultrapool (or an android APK, if you know what you're doing)

1. Decompile Ultrapool with GDRE. This will be your modding environment
    - `RE Tools` -> `Recover project`
    - Select the .exe (or .apk)
    - Make sure all the files are selected, and that "Full Recovery" is selected
    - Check `Export settings` -> `Delete auto-converted files`
    - Click `Extract`
2. Add Multrapool and Mod Loader Dev Tool to your environment (todo: global plugin)
    - Open your decompiled Ultrapool in Godot 4.5.1
    - Add `Mod Loader Dev Tool` from AssetLib to your environment 
    - Download [Cue](https://github.com/Multrapool/Cue/releases), extract it, and place it in `res://mods-unpacked/Multrapool-Cue/` (you will have to create the parent folders)
3. Test
    - Hit the play button on the top menubar. Ultraball should play! If you've installed everything correct, you should see the Multraball ball in the center of the table.

you are now ready to start developing your mod :3
