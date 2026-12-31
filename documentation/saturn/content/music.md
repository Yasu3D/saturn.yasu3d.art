# Adding Music
> [!NOTE]
> This page explains the file structure for music and chart files, and how they're read by SATURN.
> If you want to learn more about how to create charts, refer to this page:  
> [SATURN EDIT Documentation](/documentation/saturn-edit/README.md)

## Entries/Charts
**Entries** contain metadata (Title, Artist, Notes Designer, etc...), and **Charts** contain Notes and Effects.  
Every `.sat` file defines one **Entry** and one **Chart**.


## Songs
Any directory containing one or more **Entries** will be recognized as a **Song**.
Songs can be of two different types, depending on the defined Entries.

### Standard Song
A standard **Song** has four 'slots' for **Entries**, one of each **Difficulty** (Normal, Hard, Expert, Inferno).  
This means a standard **Song** can hold at most four **Entries**.

> [!IMPORTANT]
> If a **Song** directory contains two or more **Entries** with the same **Difficulty**, only the last one in *ascending alphabetical order* will appear in SATURN.
>
> Example: If a directory contains `normal_a.sat` and `normal_z.sat`, only `normal_z.sat` will appear.

### WORLD'S END Song
A WORLD'S END **Song** can hold any number of **Entries**, as long as their Difficulty is set to `WORLD'S END`.

> [!NOTE]
> Standard and WORLD'S END **Songs** can share the same directory, but in SATURN they will still be counted as separate **Songs**.
>
> Doing this is recommended, as it avoids duplicating audio, image, and video files.

> [!NOTE]
> In the 'Song Select' menu, SATURN displays the metadata of the currently selected **Entry**, not the **Song** as a whole.
> This allows each **Entry** of a **Song** to have unique metadata.

## Folders
> [!NOTE]
> When talking about file systems, the terms 'Folder' and 'Directory' are often used interchangeably.
>
> In this documentation, 'Folder' always refers to a group of **Entries** within SATURN, and 'Directory' always refers to a group of files in the file system.

SATURN can group **Entries** by various criteria, including three types that let you fully customize the appearance of the in-game **Folders**, and decide which **Entries** get sorted into them.

### Directory
**Directory Folders** are defined by the actual file structure of the Music directory.  
Any directory that contains one or more **Song** directories will be recognized as a **Directory Folder**.

The appearance of **Directory Folders** can be customized by placing a content file named `folder.sct` at the root of the **Folder's** directory.

### Genre
**Genre Folders** are defined by the 'Genre' property of an **Entry**, and are themed by content files placed in `/Music/_GenreFolders/`.

### Version
**Version Folders** are defined by the 'Version' property of an **Entry**, and are themed by content files placed in `/Music/_VersionFolders/`.

## Folder Theming
Folders are themed with content files (`.sct`).

### Properties
#### NAME
The name of the **Folder** to display in the 'Song Select' menu.

#### ID
The ID of the **Folder** that the 'Genre' or 'Version' property of an **Entry** should reference 

> [!IMPORTANT]
> The ID is case-sensitive and must be an *exact match*.

#### PRIMARY_COLOR
The main color of the **Folder**. This affects the background tint, song jacket borders, and the center color on 'Song Select Folder Cards'.

Uses a hex color in the format `AARRGGBB`

#### SECONDARY_COLOR
The accent color of the **Folder**. This only affects the side color on 'Song Select Folder Cards'.

Uses a hex color in the format `AARRGGBB`

#### BACKGROUND
The background theme changes the color/pattern of the **Folder** in the 'Folder Select' menu.  
Available backgrounds are:

| Id                        | Purpose                                   |
|---------------------------|-------------------------------------------|
| `Type_New`                | Unused                                    |
| `Type_Recommended`        | Unused                                    |
| `Type_WorldsEnd`          | WORLD'S END Songs                         |
| `Type_Favorite`           | Favorite Songs                            |
| `Type_Favorite_WorldsEnd` | Favorite WORLD'S END Songs                |
| `Genre_None`              | Songs with no defined Genre.              |
| `Genre_AnimePop`          | Songs with the Genre `AnimePop`           |
| `Genre_Vocaloid`          | Songs with the Genre `Vocaloid`           |
| `Genre_Touhou`            | Songs with the Genre `Touhou`             |
| `Genre_Musical`           | Songs with the Genre `Musical`            |
| `Genre_Variety`           | Songs with the Genre `Variety`            |
| `Genre_Original`          | Songs with the Genre `Original`           |
| `Genre_Hardcore`          | Songs with the Genre `Hardcore`           |
| `Level`                   | Songs grouped by Level                    |
| `Alphabet`                | Songs grouped by Title, Artist, etc...    |
| `ClearType_NoPlay`        | Unplayed Songs                            |
| `ClearType_Failed`        | Failed Songs                              |
| `ClearType_Clear`         | Songs where 'CLEAR' was achieved.         |
| `ClearType_Missless`      | Songs where 'MISSLESS' was achieved.      |
| `ClearType_FullCombo`     | Songs where 'FULL COMBO' was achieved.    |
| `ClearType_AllMarvelous`  | Songs where 'ALL MARVELOUS' was achieved. |
| `AllSongs`                | All Songs in one Folder                   |
| `Version_1`               | Songs with the Version `Version1`         |
| `Version_1_5`             | Songs with the Version `Version1_5`       |
| `Version_2`               | Songs with the Version `Version2`         |
| `Version_2_5`             | Songs with the Version `Version2_5`       |
| `Version_3`               | Songs with the Version `Version3`         |
| `Version_Saturn`          | Songs with the Version `SATURN`           |

#### IMAGE_PATH
The path to the image to display as the icon of the **Folder**.

#### VOICE_KEY
The dialogue key of the voice line a Navigator should say when selecting the **Folder**.  

> [!TIP]
> This value is not limited to the list of voice line keys defined by SATURN. It is instead fully customizable, which allows Navigators to say the names of any **Folder**, as long as a matching voice line is defined in the Navigator's content file.

## Icons
Every **Entry** in a **Song** with a unique jacket image automatically defines an unlockable **Icon** cosmetic.

If the **Song** is a WORLD'S END **Song**, the associated unlockable **Icons** will have a special effect applied to them.

> [!NOTE]
> To learn more about how normal Icons are defined, refer to this page:
> [Adding Icons](/documentation/saturn/content/icon.md)

## Titles
Every **Entry** in a **Song** with a unique song title automatically defines an unlockable **Title** cosmetic.

If the **Song** is a WORLD'S END **Song**, the associated unlockable **Titles** will have a special effect applied to them.

> [!NOTE]
> To learn more about how normal Titles are defined, refer to this page:
> [Adding Icons](/documentation/saturn/content/title.md)

## Location
```file
StreamingAssets/
└── Data/
    └── Music/
```

## Structure
```file
Music/
├── _GenreFolders/
│   ├── <GENRE NAME>/
│   │   ├── folder.sct
│   │   └── icon.png
│   └── <GENRE NAME>/
│       ├── folder.sct
│       └── icon.png
├── _VersionFolders/
│   ├── <VERSION NAME>/
│   │   ├── folder.sct
│   │   └── icon.png
│   └── <VERSION NAME>/
│       ├── folder.sct
│       └── icon.png
└── <Folder Name>/
    ├── <Song Name>/
    │   ├── 0_normal.sat
    │   ├── 1_hard.sat
    │   ├── 2_expert.sat
    │   ├── 3_inferno.sat
    │   ├── audio.wav
    │   ├── jacket.png
    │   └── video.webm
    └── folder.sct
```