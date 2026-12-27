# Adding Led Animations
The majority of LED animations/effects are hard-coded. However, a few of them are saved as `.png` files and can be edited.

> [!NOTE]
> Custom LED animations for the 'See You' screen can also be added to Navigators.
> For more information where to define those, refer to this page:  
> [Adding Navigators](content/navigator)

## Format
### File
LED animations are saved in a single `.png` image.

### Animation
A standard animation frame is `60px * 8px`, but non-standard resolutions are supported in special cases, such as `led_global_vfx_ripple`, with a frame resolution of `9px * 14px`.

Individual frames are separated by a 1px tall stripe of clear pixels `rgba(0, 0, 0, 0)`, and are arranged with the first frame at the top.

### Frame
A frame maps to the ring like this:

<img src="/documentation/saturn/media/leds_horizontal.png" alt="horizontal led mapping" width="512">
<img src="/documentation/saturn/media/leds_horizontal_texture.png" alt="horizontal led mapping texture" width="512" style="image-rendering: pixelated">
<img src="/documentation/saturn/media/leds_vertical.png" alt="horizontal led mapping" width="512">
<img src="/documentation/saturn/media/leds_vertical_texture.png" alt="horizontal led mapping texture" width="512" style="image-rendering: pixelated">

## Location
```file
StreamingAssets/
└── Led/
```

## Structure
```file
StreamingAssets/
└── Led/
    ├── led_gameplay_clear_am.png
    ├── led_gameplay_clear_fc.png
    ├── led_gameplay_clear_ml.png
    ├── led_gameplay_vfx_rnote.png
    ├── led_global_vfx_ripple.png
    ├── led_modeselect_input_explanation.png
    ├── led_seeyou_stageup_clear.png
    ├── led_seeyou_stageup_failed.png
    ├── led_seeyou_standard_bad.png
    ├── led_seeyou_standard_good.png
    └── led_seeyou_standard_neutral.png
```