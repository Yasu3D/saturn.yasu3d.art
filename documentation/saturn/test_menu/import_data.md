# Import Data
SATURN can copy data from a removable storage medium to import it into the game.
This enables easily adding new content or iterating existing content on arcade-style setups that don't have easy access to a mouse and keyboard.

> [!IMPORTANT]
> Ensure your installation location for SATURN has write permissions, and that there is enough space on your storage device.

## Setup
To efficiently detect files, SATURN expects a fixed data structure that resembles the data in `StreamingAssets`:
- A `../SATURN_IMPORT/` subdirectory must be in the root directory.
- Content inside the `../SATURN_IMPORT/` directory must follow the same structure as `../StreamingAssets/`, with the addition of a `../Profile/` directory to import profiles.

When set up properly, the data should be laid out like this:
```file
E:/
└── SATURN_IMPORT/
    ├── Data/
    │   ├── Music/
    │   ├── StageUp/
    │   └── Cosmetic/
    │       ├── ConsoleColor/
    │       ├── Emblem/
    │       ├── Icon/
    │       ├── JudgementLineColor/
    │       ├── Navigator/
    │       ├── NoteSound/
    │       ├── Plate/
    │       ├── SystemMusic/
    │       ├── SystemSound/
    │       └── Title/
    ├── Led/
    ├── Locales/
    └── Profile/
```

## How to Import
1. Open the Test Menu by pressing the TEST button.
2. Navigate to **IMPORT DATA**.
3. Follow the instructions on-screen.
