# Starting the Rise of Music Executable

The Rise of Music executable should be started before you start Rise of Nations (to be more exact, before you start a round). The executable is located in the `Rise_of_Music` directory (refer to the [Verify Installation](https://github.com/TypicalFooBar/Rise_of_Music/wiki/How-to-Install#verify-installation) section to see the directory structure).

# Importing Rise of Music into Steam Library as Non-Steam Game

I like to have the `Rise of Music.exe` in my Steam library for easy access.  The following instructions should help you achieve this:

At the top of Steam click Games and then select _Add a Non-Steam Game to My Library…_

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/games-add-non-steam-game.png)

Click _BROWSE..._

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/click-browse.png)

Navigate to the `Rise of Music` directory, select `Rise of Music.exe` and click _Open_

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/select-rise-of-music-click-open.png)

Now, click _ADD SELECTED PROGRAMS_

You should now see `Rise of Music` in your Steam Library

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/success.png)

# Running Rise of Music
Start the Rise of Music program.  If you’ve added it to your steam library, you may start Rise of Music just like any other Steam game with the _PLAY_ button.

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/play.png)

Rise of Music should look similar to this:

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/output.png)

All that you need to do here is select the color you will play as by typing the corresponding number [1-8]. Once you’ve selected a number, you should see the following screen:

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/output2.png)

At this point Rise of Music is ready to be used as your background audio engine. The next steps will be in the Rise of Nations game.

# Turning off In-Game Music

You must turn off in-game music; if you don’t, you will hear the music from the game and the music from Rise of Music. Follow these steps to turn off in-game music:

From the Main Menu click on _Options & Profiles_

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/turn-off1.png)

Navigate to the _Sound_ tab

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/turn-off2.png)

Uncheck _Allow In-Game Music_ (the second checkbox from the top)

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/turn-off3.png)

Click _OK_

# Changing the Music Volume

Rise of Music makes use of the music volume slider inside of Rise of Nations.  This is really convenient for tweaking the volume of the background music while inside the game.  This is located in _Options_ on the _Sound_ tab.  You can see the _Music Volume_ slider below (the second of the 3 sliders).  This slider also affects the volume of the Main Menu Music.

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/turn-off3.png)

When changing the volume in game, you **must** click _OK_ before you will notice a change in the volume (unless you are on the main menu, in which case you will notice it instantly).  When in a match, it may take up to one second before the volume changes.

Tweaking the volume by little amounts is not always noticeable.  If you make a big change (like from 100% down to 25%) you should be able to hear that the background music volume changes.  Again, you **must** click _OK_ before the music volume will be changed.

# Selecting the Rise_of_Music.bhs in a Lobby

In order for Rise of Music to work, you must run the executable **and** use the script during the game.  The script can be found in _Script_ drop-down list.

![](https://github.com/TypicalFooBar/Rise_of_Music/blob/master/Doc/Images/select-script.png)

# Non-default Steam Library Installation Location

By default, Rise of Music attempts to locate the music in the Rise of Nations directory at one of the following locations:
* 32-bit: `C:\Program Files\Steam\SteamApps\common\Rise of Nations\sounds\tracks\`
* 64-bit: `C:\Program Files (x86)\Steam\SteamApps\common\Rise of Nations\sounds\tracks\`

If you have your `Steam` directory in another location, you can edit the `C:\Program Files (x86)\Steam\steamapps\workshop\content\287450\426601899\scenario\Scripts\Rise_of_Music\Rise of Music.exe.config` file to let Rise of Music know where to look for the Rise of Nations soundtrack. That file should look like this:

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <startup> 
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
    </startup>

    <appSettings>
      <!--
      Input Steam Library Directory (Prefix) between "" (the quote),
      leaving it empty will choose the default location
      e.g.
      <add key="steamLibraryPrefix" value="D:\SteamLibrary\" />
      <add key="steamLibraryPrefix" value="E:\SteamLibrary" />
      -->
      <add key="steamLibraryPrefix" value="" />
    </appSettings>
</configuration>
```

Towards the end of the file you should see the line: `<add key="steamLibraryPrefix" value="" />`. If you had your `Steam` directory installed on `E:\Steam`, then you would replace that line with this:

```
<add key="steamLibraryPrefix" value="E:\Steam" />
```

This tells Rise of Music where to look for your steam games and ultimately the correct location of the soundtrack that comes with Rise of Nations.

# Music Mood Directories

By default, Rise of Music will use the original audio files when playing background music for the different music moods (economic, battle_victory, battle_defeat), but you can also use your own custom music, if you’d rather. After you run Rise of Music for the first time, you should see the following directory structure:
* `C:\Users\<YOUR-USERNAME>\AppData\Roaming\microsoft games\rise of nations\Rise_of_Music\`
  * `current_game\`
    * `players\`
      * `1\`
      * `2\`
      * `3\`
      * `4\`
      * `5\`
      * `6\`
      * `7\`
      * `8\`
    * `current_game.xml`
  * `sounds\`
    * `tracks\`
      * `battle_defeat\`
      * `battle_victory\`
      * `economic\`
      * `lose\`
      * `win\`
  * `config.xml`

At the top of the directory you see there is a `config.xml` file; this file contains an XML node called `<USE_CUSTOM_SOUNDTRACK>`, which is initially set to `False`.  If you change the text to read `True`, then instead of using the original files for the background music during a game of Rise of Nations, the executable will use MP3 or WAV files that are placed in the different music mood directories located at `Rise_of_Music\sounds\tracks\`.

For example, when starting a new round of Rise of Nations, the music mood is set to _economic_ in Rise of Music.  Instead of playing one of the pre-defined economic audio files from the original soundtrack, it will play a random audio file from the `Rise_of_Music\sounds\tracks\economic\` directory.  Let’s say that after a few minutes of gameplay you begin fighting and winning a battle; at this point the music will play random audio files from the `Rise_of_Music\sounds\tracks\battle_victory\` directory.

It can be fun to have your own music played at the different sections of the game where the music mood changes.  I personally use this to play the HD version of the original soundtrack, instead of the 178Kbps audio files that are shipped with the game.  If you want to switch back to using the original soundtrack, simply change the `True` back to `False` in `config.xml`.