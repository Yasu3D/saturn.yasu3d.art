# Error Messages
If SATURN encounters an error, gameplay is terminated and an error message is displayed.  
Listed here are all error messages SATURN can display, what they mean, and how to solve them.

## #0000: An unknown Error occurred.
Appears if an unhandled exception has occurred.

If it happens rarely there was likely an error in your system that the game couldn't recover from.
Please restart the game, and see if doing the same thing you did prior to the error causes it to appear again.

> [!IMPORTANT]
> If it happens repeatedly after a certain action is performed, there is likely an error in the game.  
> [Please report this issue here, with steps to reproduce the error.](https://github.com/Yasu3D/SATURN-releases/issues)

## #1000: Conflicting Content IDs were found.
Appears if any content item shares an ID with another content item of the same type.

#### Solution:
1. Go to the [Save Data Location](/documentation/saturn/operator/save_data).
2. Open `id_conflicts.txt`
3. Edit the IDs of the content items at the listed file paths, until they are all different from each other.
4. Restart the game.

## #1001: No Music Data was found.
Appears if there is no valid Music in `./Data/Music/`.  
Please add at least one Song and restart the game.
> [!TIP]
> To see how to add Songs, refer to this page:  
> [Adding Music](/documentation/saturn/content/music.md)

## #1002: No Title Data was found.
Appears if there are no valid Titles in `./Data/Title/`.  
Please add at least one Title and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding Titles](/documentation/saturn/content/title.md)  

## #1003: No Icon Data was found.
Appears if there are no valid Icons in `./Data/Icon/`.  
Please add at least one Icon and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding Icons](/documentation/saturn/content/icon.md)  

## #1004: No Plate Data was found.
Appears if there are no valid Plates in `./Data/Plate/`.  
Please add at least one Plate and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding Plates](/documentation/saturn/content/plate.md)  

## #1005: No Emblem Data was found.
Appears if there are no valid Emblems in `./Data/Emblem/`.  
Please add at least one Emblem and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding Emblems](/documentation/saturn/content/emblem.md)  

## #1006: No Navigator Data was found.
Appears if there are no valid Navigators in `./Data/Navigator/`.  
Please add at least one Navigator and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding Navigators](/documentation/saturn/content/navigator.md)  

## #1007: No Console Color Data was found.
Appears if there are no valid Console Colors in `./Data/ConsoleColor/`.  
Please add at least one Console Color and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding Console Colors](/documentation/saturn/content/console_color.md)  

## #1008: No System Music Data was found.
Appears if there is no System Music in `./Data/SystemMusic/`.  
Please add at least one System Music and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding System Music](/documentation/saturn/content/system_music.md)  

## #1009: No System Sound Data was found.
Appears if there are no valid System Sounds in `./Data/SystemSound/`.  
Please add at least one System Sound and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding System Sounds](/documentation/saturn/content/system_sound.md)  

## #1010: No Note Sound Data was found.
Appears if there are no valid Note Sounds in `./Data/NoteSound/`.  
Please add at least one Note Sound and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding Note Sounds](/documentation/saturn/content/note_sound.md)  

## #1011: No Judgement Line Color Data was found.
Appears if there are no valid Judgement Line Colors in `./Data/JudgementLineColor/`.  
Please add at least one Judgement Line Color and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding Judgement Line Colors](/documentation/saturn/content/judgement_line_color.md)

## #2001: No Locale was found.
Appears if there are no valid Locales in `./Locales/`.  
Please add at least one Locale and restart the game.
> [!TIP]
> To see how to add titles, refer to these pages:  
> [Adding Localization](/documentation/saturn/content/localization.md)  

## #2002: No LED data was found.
Appears if there are no valid LED textures in `./Led/`.  
Please add all required LED textures and restart the game.
> [!TIP]
> To see how to edit LED textures, refer to this page:  
> [Modifying LED Animations](/documentation/saturn/content/led.md)