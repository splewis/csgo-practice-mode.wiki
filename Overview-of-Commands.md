## General commands

- ``.setup`` displays the practicemode menu
- ``.help``: displays chat commands

## Saving grenade positions
- ``.nades [player or category]``: displays a menu to select saved grenade positions, this shows all frenades if no player or category is given
- ``.cats ``: displays a menu of all saved grenades by category
- ``.save <name>``: saves your current position as a grenade spot with the given name
- ``.goto [playername] <grenadeid>``: teleports you to a player's saved grenade (or your own if no player is named)

### Modifying a saved grenade
All of the following commands can only be used on _your_ grenades. They will apply to the last saved grenade you went to, whether by ``.save``, ``.nades``, or ``.goto``.
- ``.desc <description>``: adds a grenade description to your last grenade 
- ``.cat <cat1> <cat2> ...``: adds a category to your last grenade **(note: categories must be a single word)**
- ``.removecat <cat>``: removes a category from your last grenade
- ``.clearcats``: removes all categories on your last grenade

## Testing grenades
- ``.last``: teleports you back to where you threw your last grenade from
- ``.back``: teleports you back a position in your grenade history
- ``.forward``: teleports you forward a position in your grenade history
- ``.flash``:  saves you position to test flashbangs against it. Use this command in a spot you want to try to blind, then move and throw the flashbang; you will be teleported back to the position and see how effective the flashbang is
- ``.stopflash``: stops flash testing

## Miscellaneous
- ``.spawn <number>``: teleports you to a spawn # for the maps's spawns, if no number is given the nearest map spawn is used (uses your current CT/T team to decide which team's spawns to use)
- ``.worstspawn``: teleports you to your team's furthest spawn from your current position
- ``.timer``: starts a timer when you start moving in any direction, and stops it when you stop moving, telling you the duration of time between starting/stopping