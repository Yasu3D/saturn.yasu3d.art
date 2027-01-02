# Frequently Asked Questions

### Android / iOS?
---
No. SATURN was not developed/designed with mobile devices in mind.  
I also do not wish to entertain the kind of audience a mobile game attracts. Sorry, not sorry.

### Mac?
---
Buy me a Mac mini to test on, then maybe <3


### I/O Server Input: FAIL | Color: FAIL during startup.
---
If you are not running external software that handles custom Inputs and Outputs, this is expected.  
If you are, this means SATURN failed to connect to the external software.

> [!NOTE]
> For more information about custom I/O, refer to this page:  
> [Controls and LEDs](/documentation/saturn/player/controls_leds)

### How do I get Input/Lights on an ORIGINAL SOFTWARE Arcade Machine?
---
[SATURN CONSOLE](/documentation/saturn/third_party_tools?id=saturn-console) is an I/O Server that can communicate with the ORIGINAL SOFTWARE Arcade Machine hardware.

> [!NOTE]
> For more information about custom I/O, refer to this page:  
> [Controls and LEDs](/documentation/saturn/player/controls_leds)

### Error on launch: "SATURN.exe - Entry Point Not Found"
---
You are likely trying to launch SATURN on the same version of Windows 10 that the ORIGINAL SOFTWARE used.  
This version of Windows 10 (Windows 10 Enterprise LTSB 2016) is quite old, and not officially supported by Unity 6 anymore.

A workaround for this issue is using a patched UnityPlayer.dll that replaces the unsupported system calls. For more information, please refer to [UIAutomationCore Shim](/documentation/saturn/third_party_tools?id=uiautomationcore-shim).

### Why is there no content?
---
By default, SATURN only includes basic content to verify game functionality. You can make additional content yourself in [SATURN EDIT](/documentation/saturn-edit/), and share it with friends!

### Why is the Preview in the 'Song Select' Menu so delayed?
---
Please check if the `@PREVIEW_BEGIN` and `@PREVIEW_END` timestamps in your Chart files include the measure of silence at the beginning. If so, the preview will appear "delayed" despite starting at the correct time, as most of the preview will be silence.

To fix this, change the preview timestamps to a region of the Chart that contains sound.