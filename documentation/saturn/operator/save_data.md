# Save Data
SATURN saves profiles, config files, and game logs to Unity's [Application.persistentDataPath](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/application/persistentdatapath).

Windows: `C:/Users/%userprofile%/AppData/LocalLow/yasu3d/SATURN/`  
Linux: `~/.config/unity3d/yasu3d/SATURN/`

## Profiles
User profiles are saved to `/SATURN/User/<profile_id>` as `profile.sct` and `records.srt` files.

The guest profile is saved to `/SATURN/Guest/profile.sct` and can be modified to change the default settings when playing as a guest.

## Config
The Test Menu hardware and software configuration is saved to `/SATURN/machine_settings.sct`.

## ID Conflicts
If SATURN detects conflicting content IDs, a list of them will be saved to `/SATURN/id_conflicts.txt`.  

> [!NOTE]
> To avoid confusion, the file is deleted when no conflicts are found. 

## Player Log
Unity writes a log every time you play SATURN, and saves it to `/SATURN/Player.log`, and backs up the previous log to `/SATURN/Player-prev.log`.  

> [!IMPORTANT]
> When reporting an issue, you should include this log file to help with debugging.