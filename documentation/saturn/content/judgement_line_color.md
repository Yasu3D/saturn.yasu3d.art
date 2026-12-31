# Adding Judgement Line Colors
Judgement Line Colors are color schemes for the Judgement Line during gameplay.

## Format
Gradient images should have a resolution of `512px * 16px`.  
The gradient is mapped to a ring as follows:
- The **left edge** of the image begins at **6 o'clock**.
- The gradient proceeds around the ring **counterclockwise**.
- The **right edge** of the image meets up with the left edge at **6 o'clock**.

## Location
```file
StreamingAssets/
└── Data/
    └── Cosmetic/
        └── JudgementLineColor/
```

## Structure
```file
JudgementLineColor/
└── <Judgement Line Color Name>/
    ├── judgement_line_color.sct
    └── gradient.png
```