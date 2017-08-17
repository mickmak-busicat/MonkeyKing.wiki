## Bundle structure

## Config structure
Following keys are required in env config dict:
* GAME_PACKAGE(str): The game package ID.
* RUNNABLE_ACTITVITY(str): Game `launchable-activity` name. Can be found by `aapt` tool.
* SCREENS(list): List of screen info dict.
* GAME_USER_FILES
* COORDINATE_FILES
* SCREEN_FILES
* SCRIPT_FILES
* COORDINATES
* APK_LOCATION
* SCRIPTS
* GAME_PROJECT_PATH

## Special config structure
### Screen info dict
###

## Screen match checking
Monkey King uses default image comparison method to do the screen checking provided by monkeyrunner. It is a simplest pixel-by-pixel checking between two images and then return match level of them. The match level is from 0 to 1 which means 0% to 100% match.
In Monkey King script, there are several function have a parameter called `threshold`. It indicates the acceptance of matching. Default is `0.9` set in config file which means the function result is `True` when match level > 0.9 otherwise `False`.

## Screen configurations

## Position configurations

## Game reset configurations

## Game backup configurations