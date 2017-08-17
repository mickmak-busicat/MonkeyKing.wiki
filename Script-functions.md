Provided functions in MonkeyKing script.

# Useful information:

## Data type:
* float: python builtin float type
* int: python builtin int type
* str: python builtin string
* bool: python builtin boolean
* position: A tuple of int eg, (100, 240) or a position ID in config file.
* pointer: A checkpoint name in string or a line number.

## Branch Flag:
A branch flag is a bool variable that is shared over the whole program. You can only set it to be `True` or `False` by `branch-screen` function. Its main function is to work together with conditional `jump functions` to manipulate script flow.

***

# All functions:

## wait-screen
Tell monkey king to wait the target screen appears. [Check by screen image comparison](https://github.com/mickmak-busicat/MonkeyKing/wiki/Contribute-in-scripting#screen-match-checking).

_Usage: `wait-screen <screenId> <maxAttempt> <interval> <threshold> <optional>`_

**Parameters:**
* screenId(str), Screen ID in config, _Default: None_
* maxAttempt(int), Max attempt count, _Default: DEFAULTS['waitUntilScreenMaxAttempt']_
* interval(int), Time wait between attempt, _Default: DEFAULTS['waitUntilScreenInterval']_
* threshold(float), Percentage of match with current screen and Screen ID, _Default: DEFAULTS['checkScreenThreshold']_
* optional(bool), If this step failed will stop further automation if not optional, _Default: False_

## branch-screen
Mark [branch flag](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#branch-flag) to be True or False with [check by screen image comparison](https://github.com/mickmak-busicat/MonkeyKing/wiki/Contribute-in-scripting#screen-match-checking).

_Usage: `branch-screen <screenId> <threshold>`_

**Parameters:**
* screenId(str), Screen ID in config, _Default: None_
* threshold(float), Percentage of match with current screen and Screen ID, _Default: DEFAULTS['checkScreenThreshold']_

## tap-until-screen
Tell monkey king to tap on (DEFAULTS['screenCenter']) to pass screen until target screen appears. [Check by screen image comparison](https://github.com/mickmak-busicat/MonkeyKing/wiki/Contribute-in-scripting#screen-match-checking).

_Usage: `tap-until-screen <screenId> <maxTap> <interval> <threshold> <optional>`_

**Parameters:**
* screenId(str), Screen ID in config, _Default: None_
* maxTap(int), Maximum tap attempt before screen appears, _Default: DEFAULTS['waitUntilScreenMaxAttempt']_
* interval(int), Time wait between tap attempt, _Default: DEFAULTS['waitUntilScreenInterval']_
* threshold(float), Percentage of match with current screen and Screen ID, _Default: DEFAULTS['checkScreenThreshold']_
* optional(bool), If this step failed will stop further automation if not optional, _Default: False_

## pass-screen
Tell monkey king to tap on screen position to pass target screen. [Check by screen image comparison](https://github.com/mickmak-busicat/MonkeyKing/wiki/Contribute-in-scripting#screen-match-checking).

_Usage: `pass-screen <screenId> <maxAttempt> <interval> <threshold> <position> <optional>`_

**Parameters:**
* screenId(str), Screen ID in config, _Default: None_
* maxAttempt(int), Max attempt count, _Default: DEFAULTS['waitUntilScreenMaxAttempt']_
* interval(int), Time wait between attempt, _Default: DEFAULTS['waitUntilScreenInterval']_
* threshold(float), Percentage of match with current screen and Screen ID, _Default: DEFAULTS['checkScreenThreshold']_
* position([position](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#data-type)), Tap position on screen, _Default: Use position ID "pass-{screenID}" or None if position ID is not present in config_
* optional(bool), If this step failed will stop further automation if not optional, _Default: False_

## sleep
Tell monkey king to wait an amount of time.

_Usage: `sleep <duration>`_

**Parameters:**
* duration(float), Time in float, _Default: 0_

## shell
Tell monkey king to run a command on device.

_Usage: `shell <cmd>`_

**Parameters:**
* cmd(str), Command string, _Defulat: ''_

## tap
Tell monkey king to tap on a position.

_Usage: `tap <position>`_

**Parameters:**
* position([position](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#data-type)), Tap position on screen, _Default: None_

## hold
Tell monkey king to hold touch on a screen position.

_Usage: `hold <position>`_

**Parameters:**
* position([position](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#data-type)), Hold position on screen, _Default: None_

## release
Tell monkey king to release hold touch event.

_Usage: `release`_

**No parameters.**
        
## drag
Tell monkey king to perform drag gesture on screen.

_Usage: `drag <from> <to> <duration>`_

**Parameters:**
* from([position](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#data-type)), Start position, _Default: None_
* to([position](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#data-type)), End position, _Default: None_
* duration(float), Time will be used to move from start position to end position, _Default: 0_

## press
Tell monkey king to press a key. Code reference from https://developer.android.com/reference/android/view/KeyEvent.html#KEYCODE_MENU

_Usage: `press <keyCode>`_

**Parameters:**
* keyCode(str), Key code to be pressed, Default: None

## input-text
Tell monkey king to type a string.

_Usage: `input-text <text>`_

**Parameters:**
* text(str), String content, _Default: ''_

## bootup
Start the game or go back the game.

_Usage: `bootup`_

**No parameters.**

## shutdown
Close the game.

_Usage: `shutdown`_

**No parameters.**
        
## desktop
Go to desktop screen.

_Usage: `desktop`_

**No parameters.**

## backup-game
Save related files in the game folder to your computer. This will use config file.

_Usage: `backup-game`_

**No parameters.**

## reset-game
Reset the game start from beginning. This will use config.

_Usage: `reset-game`_

**No parameters.**

## jump
Tell monkey king to jump to target script label line or a line number.

_Usage: `jump <target>`_

**Parameters:**
* target([pointer](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#data-type)), Go to target line, _Default: None_

## jump-true
Tell monkey king to jump to target script checkpoint line or a line number if [branch flag](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#branch-flag) is True.

_Usage: `jump-true <target>`_

**Parameters:**
* target([pointer](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#data-type)), Go to target line, _Default: None_

## jump-false
Tell monkey king to jump to target script checkpoint line or a line number if [branch flag](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#branch-flag) is False.

_Usage: `jump-false <target>`_

**Parameters:**
* target([pointer](https://github.com/mickmak-busicat/MonkeyKing/wiki/Script-functions#data-type)), Go to target line, _Default: None_

## checkpoint
Mark current line to be checkpoint with an unique name. Uses for `jump functions`.

_Usage: `checkpoint <id>`_

**Parameters:**
* id(str), Checkpoint name, _Default: None_

## exit
Terminate whole program.

_Usage: `exit <message>`_

**Parameters:**
* message(str), Display message, _Default: 'No info'_

## save-snapshot
Save current screen to a file.

_Usage: `save-snapshot`_

**No parameters.**

## save-result-screen

_Usage: `save-result-screen`_

**No parameters.**
