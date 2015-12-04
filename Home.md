# How to use
## Prerequisite
* Winpcap installed https://www.winpcap.org/install/default.htm
* Up to date .Net framework

## Download
https://github.com/neowutran/ShinraMeter/releases

## Functionnality
* Copy/Paste dps to system clipboard
* Paste system clipboard to the game
* Reset dps
* Encounter filter
* Auto swich filter from level 60+ bosses
* Skills 
* Basic overlay
* Hotkeys
* Auto update

## Know problem
* The overlay work well in Windowed(fullscreen) & Windowed mode. Doesn't work in fullscreen mode.
* Experimental, probably many bug to find. 

## Basic usage
* Execute "Tera.DamageMeter.UI.WPF.exe"
 
![launch](http://puu.sh/lxnfd/3526c73586.png)

(it s a fully transparent window, nothing to show)
* Launch the game (note: The dps meter is completly invisible until you hit something)
* Go dps something

![First damage](http://puu.sh/lxn5E/a1b4abc3f7.png)

(the data are: total damage percentage, dps, damage dealt, crit rate, damage received)
* Its working !!

* Right click on a player and you will see is skills details (wokrs only max level skills)
 ![Skills](http://puu.sh/lxn74/acc304385d.png)

* Right click on a category (dps, crit rate ... to re-order the skills list)
exemple: crit rate
 ![SkillsR1](http://puu.sh/lxn8b/5c0303e90a.png)
 ![SkillsR2](http://puu.sh/lxnaZ/a4d897a7ed.png)

## Display
Once you see something on the dps meter, you can click on it, move it

## Encounter filter
You can filter your encounter.
There is also an auto swich filter to the bosses from level 60+ dungeon. 
Exemple: 
no filter 
 ![NoFilter](http://puu.sh/lxn5E/a1b4abc3f7.png)
filter kuma
 ![Filter](http://puu.sh/lxncE/1015e05433.png)
![NoFilter1](http://puu.sh/lxnh6/122b16af98.png)

## Configuring HotKeys
To be able to reset, copy the dps & paste it to the game, you must configure the hotkeys. 
The file you need to edit can be found here => resources/hotkeys.xml

![hotkeys xml ](http://puu.sh/lxnjL/2e5346c0f2.png)

(Available command: "{name}", "{damage_received}", "{percentage}" => percentage of the total damage dealt, "{damage_dealt}", "{dps}", "\"=> new line )

You can also see that is you press "Shift" + "End", you will copy to the system clipboard & paste the dps

Be carefull, this file is not fool proof. 

Example of copy paste:

![example copy/paste](http://puu.sh/lxnj2/d9363da7fd.png)

## Calcul
### DPS
dps = player_total_damage / (player_last_hit - player_first_hit)
### Crit rate
global_crit_rate = if(player_is_healer){
return player_heal_crit_rate
}
return player_dps_crit_rate