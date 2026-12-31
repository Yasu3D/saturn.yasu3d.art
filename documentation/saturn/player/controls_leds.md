# Controls and LEDs
For custom Input/Output solutions and arcade-style controllers, SATURN uses a local TCP connection.

1. External software polls the desired input device, translates the inputs to the format that SATURN expects, and sends it to SATURN.
2. SATURN sends LED color data to the external software, which translates it to the format that the hardware expects, and sends it to the hardware.

> [!NOTE]
> If you are a developer and wish to connect your custom Input/Output solution to SATURN, refer to this page:  
> [IO Server/Client implementation in SATURN DATA](https://github.com/Yasu3D/SaturnData/tree/master/SaturnData/IO)

## Console
SATURN offers three controller input methods: Mouse, Touch, and External.  
All three are active at all times, and their inputs are combined *additively*.

### Mouse
Press and hold <kbd>LMB</kbd> around the edge of the game viewport to simulate pressing individual keys.

> [!TIP]
> The simulated input keys are aligned with the LED preview.

### Touch
Connect a touch-supported display to your device. If Unity detects it, touch in the same area used by Mouse input to simulate pressing individual keys.

### External
Varies depending on your Input/Output solution.  
For arcade style controllers, touch the sensing area.

## Panel
SATURN offers two Panel input methods: Keyboard, and External.  
Both are active at all times, and their inputs are combined *additively*.

### Keyboard
- Press <kbd>Enter</kbd> to simulate a TEST button press.  
- Press <kbd>Backspace</kbd> to simulate a SERVICE button press.
- Press <kbd>Arrow Up</kbd> to simulate a VOLUME UP button press.
- Press <kbd>Arrow Down</kbd> to simulate a VOLUME DOWN button press.

> [!TIP]
> You can also press <kbd>Esc</kbd> to navigate backwards in the Test Menu.

### External
Varies depending on your Input/Output solution.  
For arcade style controllers, press the IO buttons.

## LEDs
SATURN offers two LED viewing methods: Preview, and External.

### Preview
Press <kbd>F1</kbd> to toggle the LED preview on/off.

### External
Varies depending on your Input/Output solution.  
For arcade style controllers, the console, panel and reader LEDs will light up.

## Reader (External only)
If your Input/Output solution has an IC card reader, it can notify SATURN when a read occurs. This allows you to log into profiles with an IC card.

## Debug
- Press <kbd>F1</kbd> to toggle the LED Preview ON/OFF.
- Press <kbd>F2</kbd> to toggle the FPS Counter ON/OFF.