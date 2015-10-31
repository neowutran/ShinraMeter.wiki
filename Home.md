# How to use
## prerequisite
* Winpcap installed https://www.winpcap.org/install/default.htm
* Up to date .Net framework


## Functionnality
* Copy dps to system clipboard
* Paste system clipboard to the game
* Reset dps
* Display dps in a minimalistic UI
* Basic overlay
* Hotkeys

## Know problem
* The overlay work well in Windowed(fullscreen) & Windowed mode. Doesn't work in fullscreen mode.
* Experimental, probably many bug to find. 

## Basic usage
* Execute "Tera.DamageMeter.exe"
 
![launch](http://puu.sh/l4bFy/0e300c7840.png)

(it s a fully transparent window, nothing to show)
* Launch the game (note: The dps meter is completly invisible until you hit something)
* Go dps something

![First damage](http://puu.sh/l4bAF/2543c416f9.png)

* Its working !!

## Display
Once you see something on the dps meter, you can click on it, resize it, move it

## Configuring HotKeys
To be able to reset, copy the dps & paste it to the game, you must configure the hotkeys. 
The file you need to edit can be found here => resources/hotkeys.xml

![hotkeys xml ](http://puu.sh/l4bIo/c08866b0da.png)

This is the default file. You can see that if you want to paste your system clipboard to the game, you need to press the "Home" key on your keyboard. 

You can also see that is you press "Alt" + "End", you will copy to the system clipboard the dps "DPS:|Character1 30% 20M 600k/s|Character2 20% 15M 400k/s" ... 

Be carefull, this file is not fool proof. 

Example of copy paste:

![example copy/paste](http://puu.sh/l4bKp/202c9e15f3.png)