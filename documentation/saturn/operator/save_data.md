# Save Data
SATURN saves profiles, config files, and game logs to Unity's [Application.persistentDataPath](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/application/persistentdatapath).

Windows: `C:/Users/%userprofile%/AppData/LocalLow/yasu3d/SATURN/`  
Linux: `~/.config/unity3d/yasu3d/SATURN/`

## Profiles
User profiles are saved to `/SATURN/User/<profile_id>` as `profile.sct` and `records.srt` files.

The guest profile is saved to `/SATURN/Guest/profile.sct` and can be modified to change the default settings when playing as a guest.

## Config
The Test Menu hardware and software configuration is saved to `/SATURN/machine_settings.sct`.