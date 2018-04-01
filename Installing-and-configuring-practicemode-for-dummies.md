(wip)

### Step 1: Installing Metamod:Source

[MetaMod:Source](http://www.sourcemm.net/downloads).


### Step 2: Installing sourcemod

[SourceMod](http://www.sourcemod.net/downloads.php)

### Step 3: Installing practicemode

Download from [the releases section](https://github.com/splewis/csgo-practice-mode/releases).

Then take the zip you downloaded above and extract **all** the files in the release zip to the ``csgo`` server directory. If you did it right, you should see a ``practicemode.smx`` file in ``addons/sourcemod/plugins``.

### Step 4: Configuring practicemode 


Make sure to [add yourself as a sourcemod admin](https://github.com/splewis/csgo-practice-mode/wiki/Command-access#adding-admins-in-sourcemod) as well. You will need this to start practicemode via the ``.setup`` command. You could also [remove the admin requirement](https://github.com/splewis/csgo-practice-mode/wiki/Command-access#launching-practicemode) for launching practicemode.

**Note**: access to the .setup requires having the sourcemod admin changemap flag ("g") by default. See [the wiki](https://github.com/splewis/csgo-practice-mode/wiki/Command-access) for more information on changing how admin access works.