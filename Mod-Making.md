[[https://github.com/VelouriasMoon/Mega-Mix-Mod-Manager/blob/main/Preview%20Images/ModCreator.png]]

An import step to installing mod is having mods. Mega Mix Mod Manager comes with a built in mod packer that will create mods in a supported format the manager can install. Note that the manager can install any zip, but using the Mod Creator is help make sure the zip is formatted correctly.

"Mod Path" is the root folder of the mod you want to pack, the structure should have the root folder act like the "romfs" folder. however a nested "romfs" will also work. your mod should follow one of these examples:  
```bash
├──romfs
    ├──rom_switch
        ├──rom
```
or 
```bash
├──rom_switch
    ├──rom
```

"Image Preview Path" should link to an image that you want to use as the mod manager preview, trying picking a cover image that properly displays what your mod is about. or just a random picture of Miku.

"Name" will be the display name for the Mod list.  
"Author" is probably you, this will show in the Mod Details panel.  
"Description" should be a small blurb about what your mod does, it will also show in the Mod Details panel.

Your Exported mod will contain a "thumbnail.jpg" and a "modinfo.yaml". the thumbnail in the image you chose and the yaml hold all the other details you entered about your mod. Including these file in root folder of your mod, and then selected that folder in the Mod Path will auto fill all the relevant info in the Mod Creator, so you don't have to retype everything if you want to repack it. 