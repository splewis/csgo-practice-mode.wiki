### Keeping your saved grenades organized

For a team server where you trust your teammates, I recommend setting ``sm_practicemode_share_all_nades 1``. This will remove the "per-user" nature of grenades, and keep them in a shared pool. This makes them easier to browse.

You can also make your life easier if you follow a consistent naming convention. Here's what I suggest:
- Name according to side, then grenade type, then a broad location, then the specific name
- Example: T smoke: A jungle smoke
- Set ``sm_practicemode_alphabetize_nades 1``, this way all your "T smoke: A" are together

Using categories effectively will also help you browse nades. E.g., going through your mirage A smokes and typing ``.cat Standard A smokes`` on each of them.

If you follow these, you can get a very organized nade menu like mine:
- http://steamcommunity.com/sharedfiles/filedetails/?id=1131737631
- http://steamcommunity.com/sharedfiles/filedetails/?id=1131737655
- http://steamcommunity.com/sharedfiles/filedetails/?id=1131737674




### Using grenade filters effectively

Both ``.nades`` and ``.throw`` accept a generic "filter" as an argument. 

A filter can take 4 forms:
- list of grenade ids: (``.throw 1 5 10``)
- a player name (``.nades splewis``) - part of the name is sufficient as long as it's unique
- a category name (``.throw standard A``) - part of the name is sufficient as long as it's unique
- "all" (``.throw all`` is fun!)
- part of a grenade names: (``.nades stairs``) - matches all nades with the filter in the grenade name
- "current" (``.throw current``): all nades on the current grenade menu you see, only works for .throw

### Difference between ``.last`` and ``.back``

The plugin maintains a history of each grenade you've thrown in your current session. It also maintains a pointer to where you are in that history when using the ``.back`` and ``.forward`` commands.

When you use ``.last``, you are always going to the LAST grenade you throw - that's the end of your history, regardless of that pointer saved.

When you use ``.back``: you are going back to one grenade BEFORE that pointer.

Example:
Throw 5 nades (call them: 1,2,3,4,5), now here's what happens when you run some commands:
- ``.back`` takes you to nade 5.
- ``.back`` takes you to nade 4.
- ``.back`` takes you to nade 3.
- ``.forward`` takes you to nade 4.
- ``.back`` takes you to nade 3.
- ``.last`` takes you to nade 5.









