The .MikuMod format is a way to simplify mod files into yaml logs that will get build into game files once installed.
Technically the format is simply a renamed zip file, but the new extension helps with sorting which mods have logs and make sure users don't try to install it like a regular mod without the manager.  

Right now this system is only in it's basics and only supports unbuilding and rebuild obj, tex, and spr databases.
Future plans for the MikuMod format include pv_db patches, str_array patches, and texture patcher which would allow mass texture replacing without needing to include and farc for each model. 