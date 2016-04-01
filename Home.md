# How to use
## Prerequisite
* Winpcap 
(
https://github.com/nmap/npcap/releases
or
http://www.win10pcap.org/download/
) (winpcap is deprecated, use raw sockets instead)
* 4.6 .Net framework
* Auto update work only for Windows 7, 8 or 10
* Add firewall exception

## Download
https://cloud.neowutran.ovh/index.php/s/e7arRRxkHEIkzU1

PS: if you are afraid of self signed certificate, you can download it from here: 

https://mega.nz/#F!NQIkRT7A!JENfWjcDYM6rMf8k7LEYxA

Forum:

http://forum.teratoday.com/topic/1316-shinrameter-open-source-tera-dps-meter/

## !!! 
### UI
When you run the shinra meter => no UI, fully invisible. Just a system tray icon to check that the dps meter can connect to the server. 

Go dps something, and the UI will show up

If you want to close the dps meter, you can just click on the system tray icon

### Network
Raw socket or winpcap

If you use raw socket, you need to allow shinra meter in the windows firewall
( https://github.com/neowutran/ShinraMeter/wiki/Window-firewall )



If that doesn't work, you can switch back to winpcap:

window.xml to switch

`<winpcap>false</winpcap>`
=>
`<winpcap>true</winpcap>`

## Functionnality
* Copy/Paste dps to system clipboard
* Paste system clipboard to the game
* Reset dps
* Encounter filter
* Auto swich filter for boss
* Skills 
* Basic overlay
* Hotkeys
* Auto update
* DOT/HOT count
* Endurance debuff detection
* http://teradps.io integration

## Informations about DOT/HOT
The DPS Meter can only count few HOT/DOT:

- Mob: The DPS meter is only able to count YOUR dot that affect the Mob.
- Yourself: The DPS meter is able to count every DOT/HOT that affect you, and every DOT/HOT that you send to other thing  
- Party member: The DPS meter is NOT ABLE to count DOT/HOT that doesn't concern yourself. 

###Exemples

Exemple 1: 
Your teammate "TOTO" took a DOT from Darkan. Your DPS meter is NOT ABLE to count the damage TOTO took from the darkan's DOT

Exemple 2: The priest of your group use a mana charge. Your DPS meter will be able to see the mana charge affecting you. It will NOT BE ABLE to see the amount received by your teammate. 

Exemple 3: Your are the priest of the group, you use a mana charge. Your DPS Meter will be able to see the amount of mana received by everyone. 

## Informations about healer stats

hit count in healer stats = every heal hit that affect other thing (even himself)

(sum of all heal hit count that affect party member) = (hit count in healer stats) - (hit count that affect the healer) - (hit count that affect other thing like pets)  

## Words used

Hdmg / Hheal / Hmana: Number of hits (crit or not)

Cdmg / CHeal: Number of crits

Avg blk: Average amount of non crit

Avg crit: Average amount of crit

Avg: Average amount of crit and non crit
  

## Know problem
* The overlay work well in Windowed(fullscreen) & Windowed mode. Doesn't work in fullscreen mode.

## My meter crashed, what should I do? 
If the dps meter crash, you will see a small popup, who tell you something like "error found". 
That will write technical data about the crash in the file "error.log". Send me the content of this file, and I will be able to fix the problem. (when you restart the meter, error.log is destroyed, be carefull)

## Basic usage
* Execute "ShinraMeter.exe"
 
* Launch the game
* Go dps something

![First damage](http://puu.sh/o2jQC/355ccd3450.png)

(the data are: total damage percentage, dps, crit rate, number of hit received, damage received)
* Its working !!

* Right click on a player and you will see is skills details
 ![Skills](http://puu.sh/o2jSS/349b2c758d.png)
 ![SkillsDetails](http://puu.sh/o2k0C/36b7679aac.png)
 ![Heal](http://puu.sh/o2jUn/9283a8e5ba.png)
 ![Mana](http://puu.sh/o2jVr/ac793a9252.png)
 ![Buff](http://puu.sh/o2jYq/52ec15ba01.png)

* Right click on a category (dps, crit rate ... to re-order the skills list)

* Click on the graph icon => endurance debuff uptime

![endurance](http://puu.sh/o2jRX/8d234f9c3a.png)

## Display
Once you see something on the dps meter, you can click on it, move it

## Encounter filter
You can filter your encounter.
There is also an auto swich filter to the bosses from level 60+ dungeon. 

## The "clock" button

Clock button disabled (default): 
The dps meter will count only skill against a specific boss entity. 
Exemple: When you fight Darkan, the dps meter will only count Darkan itself and not the ghosts

![ek1](http://puu.sh/o2jQC/355ccd3450.png)

Clock button activated: 
The dps meter will count every entity you fought during the boss fight. 
Exemple: When you fight Darkan, the dps meter will count Darkan + the ghosts

![ek2](http://puu.sh/o2k1Z/e7e5eb5e18.png)

## Config file
If your config folder is empty, just run the dps meter & close it, that will create the config file 

!!! If you modify the configuration file while the meter is running, your modification will automatically be deleted !!!

## Configuring HotKeys
To be able to reset, copy the dps & paste it to the game, you must configure the hotkeys. 
The file you need to edit can be found here => resources/config/hotkeys.xml

List of key name available: 
https://msdn.microsoft.com/en-us/library/system.windows.forms.keys%28v=vs.110%29.aspx

![hotkeys xml ](http://puu.sh/lxnjL/2e5346c0f2.png)

(Available command: "{name}", "{damage_received}", "{percentage}" => percentage of the total damage dealt, "{damage_dealt}", "{dps}", "\"=> new line )

You can also see that is you press "Shift" + "End", you will copy to the system clipboard & paste the dps

Be carefull, this file is not fool proof. 

The default hotkey are: 

reset => Suppr / Del

reset current encounter => Ctrl + Suppr / Ctrl + Del

paste dps => shift + end

paste damage received => ctrl + end

paste system clipboard => home

switch click throu => ctrl + page up

Example of copy paste:
DPS:

![example copy/paste](http://puu.sh/mUbWb/cad883992e.png)

Damage taken:

![example copy/paste2](http://puu.sh/mUbWs/0d925e7615.png)

Raw clipboard: 

![example copy/paste3](http://puu.sh/mUbWC/b24f1a707d.png)

### Configuring language
You can change the language by editing the file "resources/config/window.xml".
![language](http://puu.sh/m3Vcb/23e467d2f0.png)

The supported value are:
- NA
- EU-EN
- EU-FR
- EU-GER
- RU
- TW
- JP
- KR
- Auto (auto select a language based on the server)

### Configuring Opacity
You can change the opacity by editing the file "resources/config/window.xml"

### Other config options can be found in window.xml

![config](http://puu.sh/o2k4A/24737d4085.png)

### TeraDps.io integration
https://github.com/neowutran/ShinraMeter/wiki/TeraDps.io-integration

### Dps meter blocking
https://github.com/neowutran/ShinraMeter/wiki/Signature-based-blocking-%28KR-&-JP%29

### Streaming
If you want to do streaming using that tool => "resources/config/window.xml"
`<allow_transparency>false</allow_transparency>`

### VPN
If you use a VPN:
- Use raw socket mode 
- Add a line in resources/data/servers.txt

Exemple: if you use a VPN to go to KTera:

`xxx.xxx.xxx.xxx KR [KR] Korea VPN`

(ofcourse, remplace xxx.xxx.xxx.xxx by the IP of your VPN)

## Calcul
### DPS
dps = player_total_damage / (player_last_hit - player_first_hit)
### Crit rate
global_crit_rate = if(player_is_healer){
return player_heal_crit_rate
}
return player_dps_crit_rate

## Coming soon
- DONE: Add timestamp for each skill. 
Problem => doing that will result in a huge increase of RAM needed. with V0.58, the shinra meter use ~45Mo of RAM. With that new feature, I expect it will be something like between 100 and 150Mo of RAM after few run.
- DONE: Gl0 request (see teratoday). I need a timestamp on each skill to make it work
- DONE: Consummable & buff detection. I need a timestamp on each skill to make it work
- 3: Export data to file
- 4: Timed DPS graph, with consummable, buff and endurance debuf (that will be another project, web project)
- 5: Maybe a website with the result of each boss, to be able to share data globally.
- 6: Death detection & death / alive uptime


## Dev
![threadArchi](http://puu.sh/mT5OA/ca604794b9.png)

