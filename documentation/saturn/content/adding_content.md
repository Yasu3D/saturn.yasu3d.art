> [!NOTE]
> This section explains the file structure for content files, and how they're read by SATURN.
> If you want to learn more about how to *create* content, refer to this page:  
> <a href="/documentation/saturn-edit/index.html">SATURN EDIT Documentation</a>

> [!NOTE]
> For more information about how to add any type of content, refer to the content-specific pages.

# Adding Content
SATURN relies on loading custom, user-created content at runtime.

## Location
All custom content is located in the `StreamingAssets` directory of the game.
On Windows, the relative path from the game executable `SATURN.exe` to `StreamingAssets` is `/SATURN_Data/StreamingAssets`.

```file
SATURN/
├── SATURN_Data/
│   └── StreamingAssets <-- here!
├── SATURN.exe
├── UnityCrashHandler64.exe
└── UnityPlayer.dll
```

## Structure
Each type of content has its own directory. All files within the content directory and its subdirectories will be scanned for content to load. SATURN expects the following file structure:
```file
StreamingAssets/
├── Data/
│   ├── Cosmetic/
│   │   ├── ConsoleColor
│   │   ├── Emblem
│   │   ├── Icon
│   │   ├── JudgementLineColor
│   │   ├── Navigator
│   │   ├── NoteSound
│   │   ├── Plate
│   │   ├── SystemMusic
│   │   ├── SystemSound
│   │   └── Title
│   ├── Music
│   └── StageUp
├── Led
├── Locales
├── third_party_license.txt
└── terms_of_use.txt
```