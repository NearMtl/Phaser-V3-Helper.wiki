# General interface

@TODO interface_001

## Sections

1) Action bar control
2) Settings
3) Sprite
4) Animations
5) Atlas

### Action bar control

The action bar control are all controls available on the application, for exemple: import your sprite, save project, download atlas, etc...

### Settings

The global settings for your project, you can set your application name, the number of row / column on your sprite, anchor X / Y for the Atlas and lock the settings.

The settings will be use by default to create your animations.

> Note: Lock settings prevent the update on the existing animation. If for some reason you want update the settings only for one of your animation you can!

### Sprite

After you have import your sprite (with the action bar control), you will get a preview in this section.

> If you display the grid you will see also the grid.

### Animations

All animations you have create.

### Atlas

The Atlas JSON that you can use in your [Phaser](https://phaser.io/) application.

# How to create your first animation?

First you need to import your sprint on the action bar control and configure the settings.

> I recommend to enable the lock settings!

@TODO interface_002

To help you for the tiles visualisation i recommend to enable the grid preview.

@TODO interface_003

Now you can select you tiles you want to use for you animation by click it on it then click on the animation button to create you animation, set the animation name and click on save.

@TODO interface_004

Now if you check the animations section you will see your first animation.

@TODO interface_005

# How to build the Atlas?

When your animations are ready, you need to build your Atlas by clicking on the build button, you will see 3 options.

@TODO interface_006

1) Build Animation: Will update your unlocked animations with your current settings.
2) Build Atlas: Will create your Atlas with your current animations.
3) Build All: Will run all build, animations first then Atlas.

After you running the Build All or Build Atlas, you will see your Atlas on the Atlas section. You can now copy your JSON Atlas on your clipboard or directly download the Atlas JSON.

@TODO interface_007

# How to update one animation?

If you want to update one animation you can.

1) If your animation is locked, click on the padlock
2) To change the name click on the pencil
3) Select the frame you want update
4) Update the value you want then click on save

@TODO interface_008

# How to update multiple animations at the same time?

For example, your animation anchor not working great on your [Phaser](https://phaser.io/) application and you want to edit all anchor on all animations.

1) If your settings is locked, you need to unlock the settings
2) Change your settings
3) Be sure all animations are unlocked or click on the padlock to unlock your animation
4) Build your animation.

# How to delete animation or animation frame?

On the Animations selection, select your animation or the animation frame you want to delete then click on the trash bin.

> If you want update your atlas, you need to the build after your delete.

@TODO interface_009

# Application shortcuts

> For Windows and Linux `⌘` is `Ctrl`

- `⌘ + N`: Create new file.
- `⌘ + S`: Save your project.
- `⇧ + ⌘ + S`: Save your project as.
- `⌘ + O`: Open saved project.
- `⌘ + W`: Close the current window.
- `⌘ + I`: Import project.
- `⌘ + E`: Export project.
- `⇧ + ⌘ + 1`: Start animation build.
- `⇧ + ⌘ + 2`: Start Atlas build.
- `⇧ + ⌘ + A`: Start build all.
- `⇧ + ⌘ + Z`: Stop in progress build.
- `⇧ + ⌘ + C`: Copy the Atlas JSON to your clipboard.
- `⇧ + ⌘ + D`: Download the Atlas JSON.
- `⌘ + K`: Clear the selected items (tiles).
- `⌘ + G`: Show / hide the sprite grid.
- `⌘ + D`: Create new animation.
- `⌘ + T`: Open new window.
- `⌘ + H`: Display help page.
- `⌘ + U`: Check update.

# Encounter a bug or improvement request?

If you encounter a bug or you have improvement request, please open an issue on Github :) 