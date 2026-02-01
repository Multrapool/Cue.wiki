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
2. Set up your environment (todo: global plugin)
    - Open your decompiled Ultrapool in Godot 4.5.1
    - Add `Mod Loader Dev Tool` from AssetLib to your environment 
    - Download [Cue](https://github.com/Multrapool/Cue/releases), extract it, and place it in `res://mods-unpacked/Multrapool-Cue/` (you will have to create the parent folders)
    - (TEMPORARY) merge in these pull requests: [fixes indentation](https://github.com/GodotModding/godot-mod-loader/pull/587) [enable decompilation](https://github.com/GodotModding/godot-mod-loader/pull/588) [fixes multiple image formats](https://github.com/GodotModding/godot-mod-loader/pull/589)
    - Move your GDRE installation to `Ultrapool/addons/mod_loader/vendor/GDRE/gdre_tools.exe` (or .x86_64, or whatever the extension is). The folder "Ultrapool" should be your steam installation folder; the addons folder should be next to the game.
    - (TEMPORARY) Right click `res://utils/utils.gd` and select `ModTool: Convert script to hooked version`
3. Test
    - Hit the play button on the top menubar. Ultraball should play! If you've installed everything correct, you should see the Multraball ball in the center of the table.

you are now ready to start developing your mod :3
