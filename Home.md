Welcome to the wiki for this PuzzleScript fork!

# About this fork
This fork is primarily meant for use in my PuzzleScript projects. Feel free to use it yourself, but for now it'll be tailored to my needs and I may make breaking changes.
***
Features added:
* **key_repeat_interval_start**: Can be set in a project's prelude. If set, this will override key_repeat_interval for the first input in a set of repeated presses sent to the game. (I plan to expand on this feature eventually, allowing for things like slowly making presses sent to the game speed up as you hold a button or making the key repeat interval change again after, say, 10 repeated presses are sent to the game. No promises, though!)

Some features I might add in the future:
* Easy way to briefly display/change a sprite without adding an undo event (e.g. for visual feedback on failure to move)
  * \+ an accompanying prelude option ("**feedback_sprite_interval**"?) that determines how long these feedback sprites will be displayed for
* Expanding on the functionality of **key_repeat_interval_start** (as mentioned before)
* Settings menu
  * Possible settings:
    * Mobile control style - maybe separate settings for movement controls (swipe, joystick, d-pad) and other non-mute-button controls (toggleable menu, individual buttons, maybe gestures of some sort)
    * Control rebinding
    * Ask for confirmation before going back to menu? (something like "Are you sure you want to exit? Progress since the last level/checkpoint will be lost. [Yes/No]")
    * Undo a restart? [Yes/No]
  * Some way to add live previews of what effect a setting will have (e.g. What holding a movement key will do given the current settings)
  * **nosettings** prelude option to disable settings menu
* A settings section for projects that lets you add settings to the settings menu and reference them in rules
* Make the controls listed on the title screen change depending on input method (keyboard vs. controller) and whether or not you're on mobile
  * If I implement control rebinding, that should also affect the displayed controls