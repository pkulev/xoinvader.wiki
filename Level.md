# Level

### From the gameplay point of view, level consists of following elements:
* Background, which scrolls from top to bottom, representing player craft's movement.
Speed of background scrolling is a powerful tool, which can set general pace of the gameplay.
* Music themes, which start and finish at certain points of the level.
* Lesser enemies, coming in waves, with pre-defined attack and movement patterns.
* Boss (one or more), with a number of attack-movement patterns and so on.
* Suggestion (for future): message box with text, used for advancing through the story, or declaring level name at start, final score at end and so on.
* Different pick-ups, appearing on the screen or dropping from defeated enemies.

### From technical point of view
Level is a list of events spanning in time in some manner.
Events may be strictly sequential, or they can relate to each other in some manner, if level has some branching, and may have quite complex logical relationships in general.

Examples of events:
* Enemy wave starts
* Musical theme changes
* Level ends (due to player death or to successful finish)
* Background advance (since e.g. boss fights may vary in length, background must have a way to skip/warp/loop)
* Change of background scrolling speed (in fact, a special case of previous point)
* Some message appears and awaits for user confirmation
* Pick-up appears

Examples of event relationship:
* Boss fight starts after enemy wave has ended
* Level ends after final boss fight
* Music theme changes after sevaral waves have passed
* Background changes after user have read through messagebox series, in which we told sad story of our craft pilot
* Pick-up drops out of defeated enemy
* Pick-up scrolls down from the top after wave/boss have been successfully cleared