### Keeping your saved grenades organized



### Using grenade filters effectively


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









