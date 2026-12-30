# Adding Stage-Up Stages
Stage-Up Stages are pre-determined sets of three **Charts** to play.  

> [!IMPORTANT]
> If one or more IDs point to invalid **Entries**, the **Stage-Up Stage** will not appear in SATURN.

> [!IMPORTANT]
> If no Stage-Up Stages are defined, the game mode will be unavailable in SATURN.

## Emblems
Every **Stage-Up Stage** can define up to four unlockable **Emblem** cosmetics that require an increasingly higher clear grade to unlock.

> [!NOTE]
> To learn more about how normal Emblems are defined, refer to this page:  
> [Adding Emblems](/documentation/saturn/content/emblem.md)

## Location
```file
StreamingAssets/
└── Data/
    └── StageUp/
```

## Structure
```file
StageUp/
└── <STAGE NAME>/
    ├── stage.sct
    ├── icon.png
    ├── emblem_blue.png
    ├── emblem_silver.png
    ├── emblem_gold.png
    └── emblem_rainbow.png
```