# Adding Navigators
Navigators are characters that accompany the player throughout SATURN, and comment on their performance.  
Their dialogue is fully localizable, like the rest of SATURN as well.

## Properties
### Size
The physical size of the Navigator on the in-game canvas, in pixels.  
Default size for a square image is `1024px * 1024px`.  
Default size for a 2:1 portrait image is `512px * 1024px`.

### Offset
Offsets the Navigator on the in-game canvas, in pixels.  
This option is useful for Navigators with an asymmetrical design, where you'd like to re-center the Navigator.

### Margin
Defines the margins for the Navigator's face texture, to describe where it should be placed on the base texture. 

### Noisy
Should the Navigator never shut the fuck up?

### Textures
Navigators use the following textures:

| Id                            | Purpose                                                                                         |
|-------------------------------|-------------------------------------------------------------------------------------------------|
| `icon`                        | The icon to display when selecting a Navigator.                                                 |
| `body`                        | The main texture to display for the Navigator.                                                  |
| `face_neutral_a`              | The face to display when the Navigator's expression is set to `Neutral`                         |
| `face_neutral_b`              | \[See above] Used for blinking animation, eyes half-closed.                                     |
| `face_neutral_c`              | \[See above] Used for blinking animation, eyes closed.                                          |
| `face_amazed_a`               | The face to display when the Navigator's expression is set to `Amazed`                          |
| `face_amazed_b`               | \[See above] Used for blinking animation, eyes half-closed.                                     |
| `face_amazed_c`               | \[See above] Used for blinking animation, eyes closed.                                          |
| `face_angry_a`                | The face to display when the Navigator's expression is set to `Angry`                           |
| `face_angry_b`                | \[See above] Used for blinking animation, eyes half-closed.                                     |
| `face_angry_c`                | \[See above] Used for blinking animation, eyes closed.                                          |
| `face_grinning_a`             | The face to display when the Navigator's expression is set to `Grinning`                        |
| `face_grinning_b`             | \[See above] Used for blinking animation, eyes half-closed.                                     |
| `face_grinning_c`             | \[See above] Used for blinking animation, eyes closed.                                          |
| `face_laughing_a`             | The face to display when the Navigator's expression is set to `Laughing`                        |
| `face_laughing_b`             | \[See above] Used for blinking animation, eyes half-closed.                                     |
| `face_laughing_c`             | \[See above] Used for blinking animation, eyes closed.                                          |
| `face_smiling_a`              | The face to display when the Navigator's expression is set to `Smiling`                         |
| `face_smiling_b`              | \[See above] Used for blinking animation, eyes half-closed.                                     |
| `face_smiling_c`              | \[See above] Used for blinking animation, eyes closed.                                          |
| `face_startled_a`             | The face to display when the Navigator's expression is set to `Startled`                        |
| `face_startled_b`             | \[See above] Used for blinking animation, eyes half-closed.                                     |
| `face_startled_c`             | \[See above] Used for blinking animation, eyes closed.                                          |
| `face_surprised_a`            | The face to display when the Navigator's expression is set to `Surprised`                       |
| `face_surprised_b`            | \[See above] Used for blinking animation, eyes half-closed.                                     |
| `face_surprised_c`            | \[See above] Used for blinking animation, eyes closed.                                          |
| `face_troubled_a`             | The face to display when the Navigator's expression is set to `Troubled`                        |
| `face_troubled_b`             | \[See above] Used for blinking animation, eyes half-closed.                                     |
| `face_troubled_c`             | \[See above] Used for blinking animation, eyes closed.                                          |
| `seeyou_standard_good`        | The artwork to display on the 'See You' screen for a set where the player ranked up.            |
| `seeyou_standard_neutral`     | The artwork to display on the 'See You' screen for an average set.                              |
| `seeyou_standard_bad`         | The artwork to display on the 'See You' screen for a set where no good scores were achieved.    |
| `seeyou_stageup_clear`        | The artwork to display on the 'See You' screen when a Stage-Up stage is cleared.                |
| `seeyou_stageup_failed`       | The artwork to display on the 'See You' screen when a Stage-Up stage is failed.                 |
| `led_seeyou_standard_good`    | The LED animation to play on the 'See You' screen for a set where the player ranked up.         |
| `led_seeyou_standard_neutral` | The LED animation to play on the 'See You' screen for an average set.                           |
| `led_seeyou_standard_bad`     | The LED animation to play on the 'See You' screen for a set where no good scores were achieved. |
| `led_seeyou_stageup_clear`    | The LED animation to play on the 'See You' screen when a Stage-Up stage is cleared.             |
| `led_seeyou_stageup_failed`   | The LED animation to play on the 'See You' screen when a Stage-Up stage is failed.              |

> [!NOTE]
> The LED animations defined in this table are optional. They'll be displayed instead of the default 'See You' LED animation, to allow for custom Navigator-themed LED effects that match the displayed artwork.

> [!TIP]
> For more information about how LED animations work, refer to this page:
> [Adding LED Animations](/documentation/saturn/content/led.md)

## Writing
Navigators can have very extensive writing. They can have multiple locales, which each contain 'Dialogues' with unique Ids. Those 'Dialogues' then each contain individual 'Lines' that are chosen randomly in-game, to support having different variations of the same voice line.

If the chosen Navigator does not have writing for the Locale currently configured in SATURN, it'll default to `en-US`. If that Locale doesn't exist either, it chooses the first available Locale.

Navigators use the following Dialogue Ids:

| Id                                          | Trigger                                                                                                    | Intended Use |
|---------------------------------------------|------------------------------------------------------------------------------------------------------------|--------------|
| `attract_title_call`                        | Attract - After music ends in 'Attract' mode.                                                              |              |
| `welcome_login_scancard`                    | Login - Player scanned a card.                                                                             |              |
| `welcome_login_card_ok`                     | Login - The card scan was successful.                                                                      |              |
| `welcome_login_card_error`                  | Login - The card scan was unsuccessful.                                                                    |              |
| `welcome_login_card_new`                    | Login - The scanned card is not associated with a Profile.                                                 |              |
| `welcome_login_card_known`                  | Login - The scanned card is associated with a Profile.                                                     |              |
| `welcome_profile_new_name`                  | Profile Creation - After 'Name Entry' menu appears                                                         |              |
| `welcome_profile_new_datacreated`           | Profile Creation - After confirming entered name.                                                          |              |
| `welcome_profile_select`                    | Profile Selection for login                                                                                |              |
| `welcome_profile_link`                      | Profile Selection for linking to a card.                                                                   |              |
| `welcome_greet_new_greeting`                | 1/3 Beginning of a Session played by guest or new profile.                                                 |              |
| `welcome_greet_new_introduction`            | 2/3 See above.                                                                                             |              |
| `welcome_greet_new_tutorial`                | 3/3 See above.                                                                                             |              |
| `welcome_greet_known`                       | Beginning of a Session played by a known profile.                                                          |              |
| `welcome_greet_known_inactive`              | Beginning of a Session played by a known profile that hasn't played in a few days.                         |              |
| `welcome_greet_continue`                    | Continuing a Session                                                                                       |              |
| `welcome_greet_continue_often`              | 5 or more Continues in one Session                                                                         |              |
| `mode_select_input_explanation`             | Enter 'Mode Select' menu as a guest, or new profile.                                                       |              |
| `mode_select_greet`                         | Enter 'Mode Select' menu.                                                                                  |              |
| `mode_select_exit`                          | The player presses the 'Exit' button in the 'Mode Select' menu.                                            |              |
| `mode_select_singleplayer`                  | Player chooses 'Singleplayer'                                                                              |              |
| `mode_select_multiplayer`                   | Player chooses 'Multi Player'                                                                              |              |
| `mode_select_freetime`                      | Player chooses 'Singleplayer (Free Time)'                                                                  |              |
| `mode_select_stageup`                       | Player confirms they wish to play Stage-Up                                                                 |              |
| `mode_select_practice`                      | Player chooses 'Practice'.                                                                                 |              |
| `mode_select_myroom`                        | Player chooses 'My Room'.                                                                                  |              |
| `mode_select_timeup`                        | Timer runs out in 'Mode Select' menu.                                                                      |              |
| `mode_select_stageup_caution`               | Player chooses 'Stage-Up'                                                                                  |              |
| `song_select_greet_first`                   | Enter 'Song Select' menu for first song in Set.                                                            |              |
| `song_select_greet_next`                    | Enter 'Song Select' menu for any other song in Set.                                                        |              |
| `song_select_greet_last`                    | Enter 'Song Select' menu for last song in Set.                                                             |              |
| `song_select_exit`                          | The player presses the 'Exit' button in the 'Song Select' menu.                                            |              |
| `song_select_exit_confirm`                  | The player confirms they want to exit.                                                                     |              |
| `song_select_folder_sort_default`           | Group music by default order in 'Folder Select' menu.                                                      |              |
| `song_select_folder_sort_genre`             | Group music by Genre in 'Folder Select' menu.                                                              |              |
| `song_select_folder_sort_level`             | Group music by Level in 'Folder Select' menu.                                                              |              |
| `song_select_folder_sort_version`           | Group music by Version. in 'Folder Select' menu.                                                           |              |
| `song_select_folder_sort_title`             | Group music by Title. in 'Folder Select' menu.                                                             |              |
| `song_select_folder_sort_artist`            | Group music by Artist. in 'Folder Select' menu.                                                            |              |
| `song_select_folder_sort_notesdesigner`     | Group music by Notes Designer. in 'Folder Select' menu.                                                    |              |
| `song_select_folder_sort_cleartype`         | Group music by Clear Type. in 'Folder Select' menu.                                                        |              |
| `song_select_folder_sort_all`               | Group music by All. in 'Folder Select' menu.                                                               |              |
| `song_select_folder_genre_none`             | Select Folder with Genre 'None'.                                                                           |              |
| `song_select_folder_genre_animepop`         | Select Folder with Genre 'Anime/Pop'.                                                                      |              |
| `song_select_folder_genre_vocaloid`         | Select Folder with Genre 'Vocaloid'.                                                                       |              |
| `song_select_folder_genre_touhou`           | Select Folder with Genre 'Touhou'.                                                                         |              |
| `song_select_folder_genre_musical`          | Select Folder with Genre 'Musical'.                                                                        |              |
| `song_select_folder_genre_variety`          | Select Folder with Genre 'Variety'.                                                                        |              |
| `song_select_folder_genre_original`         | Select Folder with Genre 'Original'.                                                                       |              |
| `song_select_folder_genre_hardcore`         | Select Folder with Genre 'Hardcore'.                                                                       |              |
| `song_select_folder_level_0`                | Select Folder with Level '0'.                                                                              |              |
| `song_select_folder_level_0_plus`           | Select Folder with Level '0+'.                                                                             |              |
| `song_select_folder_level_1`                | Select Folder with Level '1'.                                                                              |              |
| `song_select_folder_level_1_plus`           | Select Folder with Level '1+'.                                                                             |              |
| `song_select_folder_level_2`                | Select Folder with Level '2'.                                                                              |              |
| `song_select_folder_level_2_plus`           | Select Folder with Level '2+'.                                                                             |              |
| `song_select_folder_level_3`                | Select Folder with Level '3'.                                                                              |              |
| `song_select_folder_level_3_plus`           | Select Folder with Level '3+'.                                                                             |              |
| `song_select_folder_level_4`                | Select Folder with Level '4'.                                                                              |              |
| `song_select_folder_level_4_plus`           | Select Folder with Level '4+'.                                                                             |              |
| `song_select_folder_level_5`                | Select Folder with Level '5'.                                                                              |              |
| `song_select_folder_level_5_plus`           | Select Folder with Level '5+'.                                                                             |              |
| `song_select_folder_level_6`                | Select Folder with Level '6'.                                                                              |              |
| `song_select_folder_level_6_plus`           | Select Folder with Level '6+'.                                                                             |              |
| `song_select_folder_level_7`                | Select Folder with Level '7'.                                                                              |              |
| `song_select_folder_level_7_plus`           | Select Folder with Level '7+'.                                                                             |              |
| `song_select_folder_level_8`                | Select Folder with Level '8'.                                                                              |              |
| `song_select_folder_level_8_plus`           | Select Folder with Level '8+'.                                                                             |              |
| `song_select_folder_level_9`                | Select Folder with Level '9'.                                                                              |              |
| `song_select_folder_level_9_plus`           | Select Folder with Level '9+'.                                                                             |              |
| `song_select_folder_level_10`               | Select Folder with Level '10'.                                                                             |              |
| `song_select_folder_level_10_plus`          | Select Folder with Level '10+'.                                                                            |              |
| `song_select_folder_level_11`               | Select Folder with Level '11'.                                                                             |              |
| `song_select_folder_level_11_plus`          | Select Folder with Level '11+'.                                                                            |              |
| `song_select_folder_level_12`               | Select Folder with Level '12'.                                                                             |              |
| `song_select_folder_level_12_plus`          | Select Folder with Level '12+'.                                                                            |              |
| `song_select_folder_level_13`               | Select Folder with Level '13'.                                                                             |              |
| `song_select_folder_level_13_plus`          | Select Folder with Level '13+'.                                                                            |              |
| `song_select_folder_level_14`               | Select Folder with Level '14'.                                                                             |              |
| `song_select_folder_level_14_plus`          | Select Folder with Level '14+'.                                                                            |              |
| `song_select_folder_level_15`               | Select Folder with Level '15'.                                                                             |              |
| `song_select_folder_level_15_plus`          | Select Folder with Level '15+'.                                                                            |              |
| `song_select_folder_no_chart`               | Select Folder with Entries that contain no Chart.                                                          |              |
| `song_select_folder_version_1`              | Select Folder with Version '1'.                                                                            |              |
| `song_select_folder_version_1_5`            | Select Folder with Version '1.5'.                                                                          |              |
| `song_select_folder_version_2`              | Select Folder with Version '2'.                                                                            |              |
| `song_select_folder_version_2_5`            | Select Folder with Version '2.5'.                                                                          |              |
| `song_select_folder_version_3`              | Select Folder with Version '3'.                                                                            |              |
| `song_select_folder_version_saturn`         | Select Folder with Version 'SATURN'.                                                                       |              |
| `song_select_folder_alphabet_blank`         | Select Folder with blank text.                                                                             |              |
| `song_select_folder_alphabet_row_a`         | Select Folder with kana row 'A'                                                                            |              |
| `song_select_folder_alphabet_row_ka`        | Select Folder with kana row 'Ka'                                                                           |              |
| `song_select_folder_alphabet_row_sa`        | Select Folder with kana row 'Sa'                                                                           |              |
| `song_select_folder_alphabet_row_ta`        | Select Folder with kana row 'Ta'                                                                           |              |
| `song_select_folder_alphabet_row_na`        | Select Folder with kana row 'Na'                                                                           |              |
| `song_select_folder_alphabet_row_ha`        | Select Folder with kana row 'Ha'                                                                           |              |
| `song_select_folder_alphabet_row_ma`        | Select Folder with kana row 'Ma'                                                                           |              |
| `song_select_folder_alphabet_row_ya`        | Select Folder with kana row 'Ya'                                                                           |              |
| `song_select_folder_alphabet_row_ra`        | Select Folder with kana row 'Ra'                                                                           |              |
| `song_select_folder_alphabet_row_wa`        | Select Folder with kana row 'Wa'                                                                           |              |
| `song_select_folder_alphabet_range_a_d`     | Select Folder with letters A-D                                                                             |              |
| `song_select_folder_alphabet_range_e_h`     | Select Folder with letters E-H                                                                             |              |
| `song_select_folder_alphabet_range_i_l`     | Select Folder with letters I-L                                                                             |              |
| `song_select_folder_alphabet_range_m_p`     | Select Folder with letters M-P                                                                             |              |
| `song_select_folder_alphabet_range_q_t`     | Select Folder with letters Q-T                                                                             |              |
| `song_select_folder_alphabet_range_u_z`     | Select Folder with letters U-Z                                                                             |              |
| `song_select_folder_alphabet_symbol`        | Select Folder with symbols text.                                                                           |              |
| `song_select_folder_cleartype_none`         | Select Folder with Clear Type 'None'                                                                       |              |
| `song_select_folder_cleartype_failed`       | Select Folder with Clear Type 'Failed'                                                                     |              |
| `song_select_folder_cleartype_clear`        | Select Folder with Clear Type 'Clear'                                                                      |              |
| `song_select_folder_cleartype_missless`     | Select Folder with Clear Type 'Missless'                                                                   |              |
| `song_select_folder_cleartype_fullcombo`    | Select Folder with Clear Type 'Full Combo'                                                                 |              |
| `song_select_folder_cleartype_allmarvelous` | Select Folder with Clear Type 'ALL Marvelous'                                                              |              |
| `song_select_folder_all`                    | Select Folder with All Songs.                                                                              |              |
| `song_select_folder_worldsend_1`            | Select WORLD'S END Folder with Difficulty ★                                                               |              |
| `song_select_folder_worldsend_2`            | Select WORLD'S END Folder with Difficulty ★★                                                             |              |
| `song_select_folder_worldsend_3`            | Select WORLD'S END Folder with Difficulty ★★★                                                           |              |
| `song_select_folder_worldsend_4`            | Select WORLD'S END Folder with Difficulty ★★★★                                                         |              |
| `song_select_folder_worldsend_5`            | Select WORLD'S END Folder with Difficulty ★★★★★                                                       |              |
| `song_select_folder_worldsend`              | Select WORLD'S END Folder.                                                                                 |              |
| `song_select_folder_favorites`              | Select Favorites Folder.                                                                                   |              |
| `song_select_folder_favorites_worldsend`    | Select Favorites WORLD'S END Folder.                                                                       |              |
| `song_select_song_sort_default`             | Sort music by default order in 'Song Select' menu.                                                         |              |
| `song_select_song_sort_level`               | Sort music by Level in 'Song Select' menu.                                                                 |              |
| `song_select_song_sort_score`               | Sort music by Score in 'Song Select' menu.                                                                 |              |
| `song_select_song_sort_cleartype`           | Sort music by Clear Type in 'Song Select' menu.                                                            |              |
| `song_select_song_sort_title`               | Sort music by Title in 'Song Select' menu.                                                                 |              |
| `song_select_song_sort_artist`              | Sort music by Artist in 'Song Select' menu.                                                                |              |
| `song_select_song_sort_notesdesigner`       | Sort music by Notes Designer in 'Song Select' menu.                                                        |              |
| `song_select_song_sort_tempo`               | Sort music by Tempo in 'Song Select' menu.                                                                 |              |
| `song_select_song_timeup`                   | Timer runs out in 'Song Select' menu.                                                                      |              |
| `song_select_finalcheck_greet`              | Player chooses a Song and begins to preview it.                                                            |              |
| `song_select_finalcheck_timeup`             | Timer runs out in 'Final Check' menu.                                                                      |              |
| `song_select_finalcheck_start`              | Player starts the Song.                                                                                    |              |
| `song_select_timeup_empty_folder`           | Timer runs out in 'Folder Select' menu, while an empty Folder is selected.                                 |              |
| `song_select_timeup_empty_song`             | Timer runs out in 'Song Select' menu, while a Song with no valid Charts is selected.                       |              |
| `song_select_timeup_no_chart`               | Timer runs out in 'Final Check' menu, while an Entry with no valid Chart is selected.                      |              |
| `stageup_select_explanation`                | 1/2 Enter 'Stage-Up' menu.                                                                                 |              |
| `stageup_select_greet`                      | 2/2 Enter 'Stage-Up' menu.                                                                                 |              |
| `stageup_song_1`                            | 'Final Check' menu for first song in Stage-Up mode.                                                        |              |
| `stageup_song_2`                            | 'Final Check' menu for second song in Stage-Up mode.                                                       |              |
| `stageup_song_3`                            | 'Final Check' menu for third song in Stage-Up mode.                                                        |              |
| `stageup_start`                             | Player starts the Song in Stage-Up mode.                                                                   |              |
| `stageup_timeup`                            | Timer runs out in 'Stage-Up Select' menu.                                                                  |              |
| `stageup_clear`                             | Stage-Up clear animation finishes playing.                                                                 |              |
| `settings_mute`                             | The Navigator is muted in 'Options' menu.                                                                  |              |
| `settings_mute_noisy`                       | The Navigator is set to be 'Noisy', and the Player attempts to mute them by setting Navigator Volume to 0. |              |
| `gameplay_cheer_1`                          | The Clear Gauge reaches 33% completion.                                                                    |              |
| `gameplay_cheer_2`                          | The Clear Gauge reaches 50% completion.                                                                    |              |
| `gameplay_cheer_3`                          | The Clear Gauge reaches 66% completion.                                                                    |              |
| `gameplay_cheer_noisy`                      | Played at regular intervals, if Navigator is set to be 'Noisy'.                                            |              |
| `gameplay_cheer_clear`                      | The Clear Gauge surpasses the Clear Threshold.                                                             |              |
| `gameplay_cheer_clear_loss`                 | The Clear Gauge falls below the Clear Threshold.                                                           |              |
| `gameplay_clear_1`                          | Achieved 'CLEAR' with Missless or lower.                                                                   |              |
| `gameplay_clear_2`                          | Achieved 'CLEAR' with Full Combo.                                                                          |              |
| `gameplay_clear_3`                          | Achieved 'CLEAR' with ALL Marvelous.                                                                       |              |
| `gameplay_missless`                         | Achieved 'Missless'                                                                                        |              |
| `gameplay_fullcombo`                        | Achieved 'Full Combo'                                                                                      |              |
| `gameplay_allmarvelous`                     | Achieved 'ALL Marvelous'                                                                                   |              |
| `gameplay_new_record`                       | Achieved new record, after score finishes counting in 'Results' menu.                                      |              |
| `gameplay_result_rate_d`                    | Achieved Rate 'D', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_c`                    | Achieved Rate 'C', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_b`                    | Achieved Rate 'B', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_a`                    | Achieved Rate 'A', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_aa`                   | Achieved Rate 'AA', after score finishes counting in 'Results' menu.                                       |              |
| `gameplay_result_rate_aaa`                  | Achieved Rate 'AAA', after score finishes counting in 'Results' menu.                                      |              |
| `gameplay_result_rate_s`                    | Achieved Rate 'S', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_s_plus`               | Achieved Rate 'S+', after score finishes counting in 'Results' menu.                                       |              |
| `gameplay_result_rate_ss`                   | Achieved Rate 'SS', after score finishes counting in 'Results' menu.                                       |              |
| `gameplay_result_rate_ss_plus`              | Achieved Rate 'SS+', after score finishes counting in 'Results' menu.                                      |              |
| `gameplay_result_rate_sss`                  | Achieved Rate 'SSS', after score finishes counting in 'Results' menu.                                      |              |
| `gameplay_result_rate_sss_plus`             | Achieved Rate 'SSS+', after score finishes counting in 'Results' menu.                                     |              |
| `gameplay_result_rate_master`               | Achieved Rate 'MASTER', after score finishes counting in 'Results' menu.                                   |              |
| `gameplay_result_rate_d_reaction`           | Achieved Rate 'D', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_c_reaction`           | Achieved Rate 'C', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_b_reaction`           | Achieved Rate 'B', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_a_reaction`           | Achieved Rate 'A', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_aa_reaction`          | Achieved Rate 'AA', after score finishes counting in 'Results' menu.                                       |              |
| `gameplay_result_rate_aaa_reaction`         | Achieved Rate 'AAA', after score finishes counting in 'Results' menu.                                      |              |
| `gameplay_result_rate_s_reaction`           | Achieved Rate 'S', after score finishes counting in 'Results' menu.                                        |              |
| `gameplay_result_rate_s_plus_reaction`      | Achieved Rate 'S+', after score finishes counting in 'Results' menu.                                       |              |
| `gameplay_result_rate_ss_reaction`          | Achieved Rate 'SS', after score finishes counting in 'Results' menu.                                       |              |
| `gameplay_result_rate_ss_plus_reaction`     | Achieved Rate 'SS+', after score finishes counting in 'Results' menu.                                      |              |
| `gameplay_result_rate_sss_reaction`         | Achieved Rate 'SSS', after score finishes counting in 'Results' menu.                                      |              |
| `gameplay_result_rate_sss_plus_reaction`    | Achieved Rate 'SSS+', after score finishes counting in 'Results' menu.                                     |              |
| `gameplay_result_rate_master_reaction`      | Achieved Rate 'MASTER', after score finishes counting in 'Results' menu.                                   |              |
| `gameplay_multi_rank_1`                     | Achieved Rank '1' in multiplayer.                                                                          |              |
| `gameplay_multi_rank_2`                     | Achieved Rank '2' in multiplayer.                                                                          |              |
| `gameplay_multi_rank_3`                     | Achieved Rank '3' in multiplayer.                                                                          |              |
| `gameplay_multi_rank_4`                     | Achieved Rank '4' in multiplayer.                                                                          |              |
| `summary_greet`                             | After the set summary appears.                                                                             |              |
| `summary_level_up`                          | The player gained enough Exp to level up.                                                                  |              |
| `summary_item_get`                          | The player unlocked a new item.                                                                            |              |
| `seeyou_standard_bad`                       | The last Set in the finished Session consisted of only bad scores.                                         |              |
| `seeyou_standard_neutral`                   | The last Set in the finished Session consisted of average scores.                                          |              |
| `seeyou_standard_good`                      | The last Set in the finished Session had a new personal best.                                              |              |
| `seeyou_stageup_failed`                     | The attempted Stage-Up Set was failed.                                                                     |              |
| `seeyou_stageup_clear`                      | The attempted Stage-Up Set was cleared.                                                                    |              |
| `timer_warning`                             | The timer has 10 seconds remaining.                                                                        |              |
| `myroom_greet`                              | Enter 'My Room' menu.                                                                                      |              |
| `myroom_navigator_change`                   | The Navigator is chosen in 'My Room' menu.                                                                 |              |
| `myroom_continue`                           | The 'Continue?' prompt appears.                                                                            |              |
| `myroom_timeup`                             | The Timer runs out in the 'My Room' menu.                                                                  |              |
| `tutorial_greet`                            | Tutorial                                                                                                   |              |
| `tutorial_console`                          | Tutorial                                                                                                   |              |
| `tutorial_note`                             | Tutorial                                                                                                   |              |
| `tutorial_note_touch_1`                     | Tutorial                                                                                                   |              |
| `tutorial_note_touch_2`                     | Tutorial                                                                                                   |              |
| `tutorial_note_touch_player_turn`           | Tutorial                                                                                                   |              |
| `tutorial_note_touch_judge_good`            | Tutorial                                                                                                   |              |
| `tutorial_note_touch_judge_bad`             | Tutorial                                                                                                   |              |
| `tutorial_note_hold_1`                      | Tutorial                                                                                                   |              |
| `tutorial_note_hold_2`                      | Tutorial                                                                                                   |              |
| `tutorial_note_hold_player_turn`            | Tutorial                                                                                                   |              |
| `tutorial_note_hold_judge_good`             | Tutorial                                                                                                   |              |
| `tutorial_note_hold_judge_bad`              | Tutorial                                                                                                   |              |
| `tutorial_note_chain_1`                     | Tutorial                                                                                                   |              |
| `tutorial_note_chain_2`                     | Tutorial                                                                                                   |              |
| `tutorial_note_chain_player_turn`           | Tutorial                                                                                                   |              |
| `tutorial_note_chain_judge_good`            | Tutorial                                                                                                   |              |
| `tutorial_note_chain_judge_bad`             | Tutorial                                                                                                   |              |
| `tutorial_note_slide_snap`                  | Tutorial                                                                                                   |              |
| `tutorial_note_slide_snap_1`                | Tutorial                                                                                                   |              |
| `tutorial_note_slide_snap_2`                | Tutorial                                                                                                   |              |
| `tutorial_note_slide_snap_3`                | Tutorial                                                                                                   |              |
| `tutorial_note_slide_snap_4`                | Tutorial                                                                                                   |              |
| `tutorial_note_slide_snap_player_turn`      | Tutorial                                                                                                   |              |
| `tutorial_note_slide_snap_judge_good`       | Tutorial                                                                                                   |              |
| `tutorial_note_slide_snap_judge_bad`        | Tutorial                                                                                                   |              |
| `tutorial_clear_gauge`                      | Tutorial                                                                                                   |              |
| `tutorial_clear_threshold`                  | Tutorial                                                                                                   |              |
| `tutorial_clear_nofail`                     | Tutorial                                                                                                   |              |
| `tutorial_goodbye`                          | Tutorial                                                                                                   |              |


## Location
```file
StreamingAssets/
└── Data/
    └── Cosmetic/
        └── Navigator/
```

## Structure
```file
Navigator/
└── <Navigator Name>/
    ├── images/
    │   ├── icon.png
    │   ├── body.png
    │   └── etc...
    ├── audio/
    │   ├── attract_title_call.wav
    │   ├── welcome_greet_known_0.wav
    │   ├── welcome_greet_known_1.wav
    │   └── etc...
    └── navigator.sct
```