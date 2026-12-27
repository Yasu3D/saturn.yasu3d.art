# Adding Console Colors
Console Colors are color schemes for the Console LEDs during gameplay.

## Properties
### ColorA, ColorB, ColorC
Colors to display in-game, when choosing a Console Color in the 'Options' menu.
- A is the color to display for areas with hidden lanes.
- B is the color to display for areas with visible lanes.
- C is the color to display for areas with active notes.

### LedA, LedB, LedC
Colors to send to external LEDs.
- A is the color to display for areas with hidden lanes.
- B is the color to display for areas with visible lanes.
- C is the color to display for areas with active notes.

> [!TIP]
> If you want to get really technical, you can review the Datasheet of the LEDs your hardware uses to see how RGB values map to real-world color output, and adjust the LED color properties accordingly.

## Location
```file
StreamingAssets/
└── Data/
    └── Cosmetic/
        └── ConsoleColor/
```

## Structure
Console Colors are single files. They can be grouped together in the same directory, to sort them by theme/origin/etc.

```file
ConsoleColor/
├── console_color_1.sct
├── console_color_2.sct
└── console_color_3.sct
```