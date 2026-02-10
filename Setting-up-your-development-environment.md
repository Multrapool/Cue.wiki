You'll need:
- [Godot 4.5.1](https://godotengine.org/download/archive/4.5.1-stable)
- [Godot RE Tools](https://github.com/GDRETools/gdsdecomp/releases)
- A steam install of Ultrapool (or an android APK, if you know what you're doing)

1. Decompile Ultrapool with Godot RE Tools. This will be your modding environment
    - `RE Tools` -> `Recover project`
    - Select the .exe (or .apk)
    - Make sure all the files are checked, and that "Full Recovery" is selected
    - Enable `Export settings` -> `Delete auto-converted files`
    - Set the extract folder to whatever you'd like (a good option is a `decompiled` folder inside your Steam installation folder)
    - Click `Extract`
    - If the resulting decompilation doesn't have a `project.godot` file in it, repeat step 1
2. Set up your environment (todo: global plugin)
    - Open your decompiled Ultrapool in Godot 4.5.1
    - Search for the "Multrapool Bridge" plugin in the AssetLib page, add it to your project, and enable it
        - (For now, the plugin isn't in the AssetLib. Download it from [here](https://github.com/Multrapool/Bridge/releases) instead and go to AssetLib > Import to import the plugin)
    - Go to Project > Tools > Multrapool Bridge: Init Environment and select it
    - In Project > Project Settings > Globals, add `res://addons/mod_loader/mod_loader_store.gd` and then `res://addons/mod_loader/mod_loader.gd` to the globals list. `ModLoaderStore` should be first and `ModLoader` should be second
    - Reload your project

3. Test
    - Hit the play button on the top menubar. Ultraball should play! If you've installed everything correct, you should see the Multraball ball in the center of the table.

you are now ready to start developing your mod :3

## Important tips

- Press "~" to open the debug console! There you can spawn in balls, give yourself money, and even win the round

<details>
<summary>Old instructions (not needed)</summary>

    - Add `Mod Loader Dev Tool` from AssetLib to your environment 
    - Download [Cue](https://github.com/Multrapool/Cue/releases) and extract it. Then, take `Multrapool-Cue\mods-unpacked\Multrapool-Cue` and place it in `res://mods-unpacked/Multrapool-Cue/` (you will have to create the parent folders.) You can delete the rest of the .zip file
    - (TEMPORARY) merge in these pull requests: [fixes indentation](https://github.com/GodotModding/godot-mod-loader/pull/587) [enable decompilation](https://github.com/GodotModding/godot-mod-loader/pull/588) [fixes multiple image formats](https://github.com/GodotModding/godot-mod-tool/pull/152)
    - (TEMPORARY) Right click `res://utils/utils.gd` and select `ModTool: Convert script to hooked version`
    - (TEMPORARY) Right click `res://event_manager.gd` and select `ModTool: Convert script to hooked version`
    - (TEMPORARY) Right click `res://ui/shop.gd` and select `ModTool: Convert script to hooked version`
    - (TEMPORARY) Right click `res://Game.gd` and select `ModTool: Convert script to hooked version`
    - (TEMPORARY) Right click `res://droplet.gd` and select `ModTool: Convert script to hooked version`
    - (TEMPORARY) Right click `res://ball.gd` and select `ModTool: Convert script to hooked version`
    - Add the following line of code to your `mod_main.gd` file above all functions: `var CUE := load("res://mods-unpacked/Multrapool-Cue/cue.gd")`

</details>