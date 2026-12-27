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
> [Adding LED Animations](content/led)

## Writing
Navigators can have very extensive writing. They can have multiple locales, which each contain 'Dialogues' with unique Ids. Those 'Dialogues' then each contain individual 'Lines' that are chosen randomly in-game, to support having different variations of the same voice line.

If the chosen Navigator does not have writing for the Locale currently configured in SATURN, it'll default to `en-US`. If that Locale doesn't exist either, it chooses the first available Locale.

Navigators use the following Dialogue Ids:

| Id                                          | Trigger | Intended Use |
|---------------------------------------------|---------|--------------|
| `attract_title_call`                        |         |              |
| `welcome_login_scancard`                    |         |              |
| `welcome_login_card_ok`                     |         |              |
| `welcome_login_card_error`                  |         |              |
| `welcome_login_card_new`                    |         |              |
| `welcome_login_card_known`                  |         |              |
| `welcome_profile_new_name`                  |         |              |
| `welcome_profile_new_datacreated`           |         |              |
| `welcome_profile_select`                    |         |              |
| `welcome_profile_link`                      |         |              |
| `welcome_greet_new_greeting`                |         |              |
| `welcome_greet_new_introduction`            |         |              |
| `welcome_greet_new_tutorial`                |         |              |
| `welcome_greet_known`                       |         |              |
| `welcome_greet_known_inactive`              |         |              |
| `welcome_greet_continue`                    |         |              |
| `welcome_greet_continue_often`              |         |              |
| `mode_select_input_explanation`             |         |              |
| `mode_select_greet`                         |         |              |
| `mode_select_exit`                          |         |              |
| `mode_select_singleplayer`                  |         |              |
| `mode_select_multiplayer`                   |         |              |
| `mode_select_freetime`                      |         |              |
| `mode_select_stageup`                       |         |              |
| `mode_select_practice`                      |         |              |
| `mode_select_myroom`                        |         |              |
| `mode_select_timeup`                        |         |              |
| `mode_select_stageup_caution`               |         |              |
| `song_select_greet_first`                   |         |              |
| `song_select_greet_next`                    |         |              |
| `song_select_greet_last`                    |         |              |
| `song_select_exit`                          |         |              |
| `song_select_exit_confirm`                  |         |              |
| `song_select_folder_sort_default`           |         |              |
| `song_select_folder_sort_genre`             |         |              |
| `song_select_folder_sort_level`             |         |              |
| `song_select_folder_sort_version`           |         |              |
| `song_select_folder_sort_title`             |         |              |
| `song_select_folder_sort_artist`            |         |              |
| `song_select_folder_sort_notesdesigner`     |         |              |
| `song_select_folder_sort_cleartype`         |         |              |
| `song_select_folder_sort_all`               |         |              |
| `song_select_folder_genre_none`             |         |              |
| `song_select_folder_genre_animepop`         |         |              |
| `song_select_folder_genre_vocaloid`         |         |              |
| `song_select_folder_genre_touhou`           |         |              |
| `song_select_folder_genre_musical`          |         |              |
| `song_select_folder_genre_variety`          |         |              |
| `song_select_folder_genre_original`         |         |              |
| `song_select_folder_genre_hardcore`         |         |              |
| `song_select_folder_level_0`                |         |              |
| `song_select_folder_level_0_plus`           |         |              |
| `song_select_folder_level_1`                |         |              |
| `song_select_folder_level_1_plus`           |         |              |
| `song_select_folder_level_2`                |         |              |
| `song_select_folder_level_2_plus`           |         |              |
| `song_select_folder_level_3`                |         |              |
| `song_select_folder_level_3_plus`           |         |              |
| `song_select_folder_level_4`                |         |              |
| `song_select_folder_level_4_plus`           |         |              |
| `song_select_folder_level_5`                |         |              |
| `song_select_folder_level_5_plus`           |         |              |
| `song_select_folder_level_6`                |         |              |
| `song_select_folder_level_6_plus`           |         |              |
| `song_select_folder_level_7`                |         |              |
| `song_select_folder_level_7_plus`           |         |              |
| `song_select_folder_level_8`                |         |              |
| `song_select_folder_level_8_plus`           |         |              |
| `song_select_folder_level_9`                |         |              |
| `song_select_folder_level_9_plus`           |         |              |
| `song_select_folder_level_10`               |         |              |
| `song_select_folder_level_10_plus`          |         |              |
| `song_select_folder_level_11`               |         |              |
| `song_select_folder_level_11_plus`          |         |              |
| `song_select_folder_level_12`               |         |              |
| `song_select_folder_level_12_plus`          |         |              |
| `song_select_folder_level_13`               |         |              |
| `song_select_folder_level_13_plus`          |         |              |
| `song_select_folder_level_14`               |         |              |
| `song_select_folder_level_14_plus`          |         |              |
| `song_select_folder_level_15`               |         |              |
| `song_select_folder_level_15_plus`          |         |              |
| `song_select_folder_no_chart`               |         |              |
| `song_select_folder_version_1`              |         |              |
| `song_select_folder_version_1_5`            |         |              |
| `song_select_folder_version_2`              |         |              |
| `song_select_folder_version_2_5`            |         |              |
| `song_select_folder_version_3`              |         |              |
| `song_select_folder_version_SATURN`         |         |              |
| `song_select_folder_alphabet_blank`         |         |              |
| `song_select_folder_alphabet_row_a`         |         |              |
| `song_select_folder_alphabet_row_ka`        |         |              |
| `song_select_folder_alphabet_row_sa`        |         |              |
| `song_select_folder_alphabet_row_ta`        |         |              |
| `song_select_folder_alphabet_row_na`        |         |              |
| `song_select_folder_alphabet_row_ha`        |         |              |
| `song_select_folder_alphabet_row_ma`        |         |              |
| `song_select_folder_alphabet_row_ya`        |         |              |
| `song_select_folder_alphabet_row_ra`        |         |              |
| `song_select_folder_alphabet_row_wa`        |         |              |
| `song_select_folder_alphabet_range_a_d`     |         |              |
| `song_select_folder_alphabet_range_e_h`     |         |              |
| `song_select_folder_alphabet_range_i_l`     |         |              |
| `song_select_folder_alphabet_range_m_p`     |         |              |
| `song_select_folder_alphabet_range_q_t`     |         |              |
| `song_select_folder_alphabet_range_u_z`     |         |              |
| `song_select_folder_alphabet_symbol`        |         |              |
| `song_select_folder_cleartype_none`         |         |              |
| `song_select_folder_cleartype_failed`       |         |              |
| `song_select_folder_cleartype_clear`        |         |              |
| `song_select_folder_cleartype_missless`     |         |              |
| `song_select_folder_cleartype_fullcombo`    |         |              |
| `song_select_folder_cleartype_allmarvelous` |         |              |
| `song_select_folder_all`                    |         |              |
| `song_select_folder_worldsend_1`            |         |              |
| `song_select_folder_worldsend_2`            |         |              |
| `song_select_folder_worldsend_3`            |         |              |
| `song_select_folder_worldsend_4`            |         |              |
| `song_select_folder_worldsend_5`            |         |              |
| `song_select_folder_worldsend`              |         |              |
| `song_select_folder_favorites`              |         |              |
| `song_select_folder_favorites_worldsend`    |         |              |
| `song_select_song_sort_default`             |         |              |
| `song_select_song_sort_level`               |         |              |
| `song_select_song_sort_score`               |         |              |
| `song_select_song_sort_cleartype`           |         |              |
| `song_select_song_sort_title`               |         |              |
| `song_select_song_sort_artist`              |         |              |
| `song_select_song_sort_notesdesigner`       |         |              |
| `song_select_song_sort_tempo`               |         |              |
| `song_select_song_timeup`                   |         |              |
| `song_select_finalcheck_greet`              |         |              |
| `song_select_finalcheck_timeup`             |         |              |
| `song_select_finalcheck_start`              |         |              |
| `song_select_timeup_empty_folder`           |         |              |
| `song_select_timeup_no_chart`               |         |              |
| `stageup_select_explanation`                |         |              |
| `stageup_select_greet`                      |         |              |
| `stageup_song_1`                            |         |              |
| `stageup_song_2`                            |         |              |
| `stageup_song_3`                            |         |              |
| `stageup_start`                             |         |              |
| `stageup_timeup`                            |         |              |
| `stageup_clear`                             |         |              |
| `settings_selected`                         |         |              |
| `settings_mute`                             |         |              |
| `settings_mute_noisy`                       |         |              |
| `gameplay_cheer_1`                          |         |              |
| `gameplay_cheer_2`                          |         |              |
| `gameplay_cheer_3`                          |         |              |
| `gameplay_cheer_noisy`                      |         |              |
| `gameplay_cheer_clear`                      |         |              |
| `gameplay_cheer_clear_loss`                 |         |              |
| `gameplay_clear_1`                          |         |              |
| `gameplay_clear_2`                          |         |              |
| `gameplay_clear_3`                          |         |              |
| `gameplay_missless`                         |         |              |
| `gameplay_fullcombo`                        |         |              |
| `gameplay_allmarvelous`                     |         |              |
| `gameplay_new_record`                       |         |              |
| `gameplay_result_rate_d`                    |         |              |
| `gameplay_result_rate_c`                    |         |              |
| `gameplay_result_rate_b`                    |         |              |
| `gameplay_result_rate_a`                    |         |              |
| `gameplay_result_rate_aa`                   |         |              |
| `gameplay_result_rate_aaa`                  |         |              |
| `gameplay_result_rate_s`                    |         |              |
| `gameplay_result_rate_s_plus`               |         |              |
| `gameplay_result_rate_ss`                   |         |              |
| `gameplay_result_rate_ss_plus`              |         |              |
| `gameplay_result_rate_sss`                  |         |              |
| `gameplay_result_rate_sss_plus`             |         |              |
| `gameplay_result_rate_master`               |         |              |
| `gameplay_multi_rank_1`                     |         |              |
| `gameplay_multi_rank_2`                     |         |              |
| `gameplay_multi_rank_3`                     |         |              |
| `gameplay_multi_rank_4`                     |         |              |
| `summary_greet`                             |         |              |
| `summary_level_up`                          |         |              |
| `summary_item_get`                          |         |              |
| `seeyou_standard_bad`                       |         |              |
| `seeyou_standard_neutral`                   |         |              |
| `seeyou_standard_good`                      |         |              |
| `seeyou_stageup_failed`                     |         |              |
| `seeyou_stageup_clear`                      |         |              |
| `timer_warning`                             |         |              |
| `myroom_greet`                              |         |              |
| `myroom_navigator_change`                   |         |              |
| `myroom_continue`                           |         |              |
| `myroom_timeup`                             |         |              |
| `tutorial_greet`                            |         |              |
| `tutorial_console`                          |         |              |
| `tutorial_note`                             |         |              |
| `tutorial_note_touch_1`                     |         |              |
| `tutorial_note_touch_2`                     |         |              |
| `tutorial_note_touch_player_turn`           |         |              |
| `tutorial_note_touch_judge_good`            |         |              |
| `tutorial_note_touch_judge_bad`             |         |              |
| `tutorial_note_hold_1`                      |         |              |
| `tutorial_note_hold_2`                      |         |              |
| `tutorial_note_hold_player_turn`            |         |              |
| `tutorial_note_hold_judge_good`             |         |              |
| `tutorial_note_hold_judge_bad`              |         |              |
| `tutorial_note_chain_1`                     |         |              |
| `tutorial_note_chain_2`                     |         |              |
| `tutorial_note_chain_player_turn`           |         |              |
| `tutorial_note_chain_judge_good`            |         |              |
| `tutorial_note_chain_judge_bad`             |         |              |
| `tutorial_note_slide_snap`                  |         |              |
| `tutorial_note_slide_snap_1`                |         |              |
| `tutorial_note_slide_snap_2`                |         |              |
| `tutorial_note_slide_snap_3`                |         |              |
| `tutorial_note_slide_snap_4`                |         |              |
| `tutorial_note_slide_snap_player_turn`      |         |              |
| `tutorial_note_slide_snap_judge_good`       |         |              |
| `tutorial_note_slide_snap_judge_bad`        |         |              |
| `tutorial_clear_gauge`                      |         |              |
| `tutorial_clear_threshold`                  |         |              |
| `tutorial_clear_nofail`                     |         |              |
| `tutorial_goodbye`                          |         |              |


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