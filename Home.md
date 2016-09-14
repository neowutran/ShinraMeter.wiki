# How to use

## Download
https://neowutran.ovh/updates/

## Prerequisite

1. 4.6 .Net framework (so, need Windows 7sp1 or newer)
2. Network part: either
    * [Add firewall exception](https://github.com/neowutran/ShinraMeter/wiki/Window-firewall) (needed only in raw sockets mode)

    or

    * Install [Npcap](https://github.com/nmap/npcap/releases) (needed only if raw sockets is not suitable)

## Forum:
https://discord.gg/anUXQTp

## IMPORTANT NOTE
Do not put the config files in read-only mode, this will prevent meter from loading them and make the meter crash on exit. The meter need access to modify these files to save actual settings.

## Network
Raw socket or winpcap

If you use raw sockets, you need to allow shinra meter in the windows firewall
( https://github.com/neowutran/ShinraMeter/wiki/Window-firewall )

If *pcap is not installed - meter fallbacks to raw sockets mode.
If *pcap is installed - You can edit window.xml to switch

- `<winpcap>false</winpcap>` for raw sockets

   or 

- `<winpcap>true</winpcap>` for winpcap mode


## Functionnality
* Copy/Paste dps to system clipboard
* Paste system clipboard to the game
* Reset dps
* Encounter filter
* Auto swich filter for boss
* Skills 
* Notify systeme
* Basic overlay
* Hotkeys
* Excel export
* Ingame chat copy/paste
* Auto update
* DOT/HOT count
* buff and debuff detection
* http://moongourd.net/ integration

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
  
## My meter crashed, what should I do? 
If the dps meter crash, you will see a small popup, who tell you something like "error found". 
That will write technical data about the crash in the file "error.log". Send me the content of this file, and I will be able to fix the problem.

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

## System tray icon 

![system tray](http://puu.sh/o2k3u/293c025eeb.png)
If the dps meter goes in the background without any reason, click on the icon tray. 
If you want to switch between "always visible" and "visible only when Tera is the active window", double click on the icon tray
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

## Configuring HotKeys
To be able to reset, copy the dps & paste it to the game, you must configure the hotkeys. 
The file you need to edit can be found here => resources/config/hotkeys.xml

List of key name available: 
https://msdn.microsoft.com/en-us/library/system.windows.forms.keys%28v=vs.110%29.aspx

![hotkeys xml ](http://puu.sh/lxnjL/2e5346c0f2.png)

(Available command: "{name}", "{damage_received}", "{percentage}" => percentage of the total damage dealt, "{damage_dealt}", "{dps}", "{global_dps}", "{deaths}", "{death_duration}", "{biggest_crit}", "{fullname}", "{interval}",   "\"=> new line )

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

### Excel export
In window.xml => `<excel>true</excel>`
Once you have done this, when you kill a boss, a excel file will be stored by default in `My Documents/ShinraMeter/`
You can change the save path by edition "excel_save_path" in the 'resources/config/window.xml' config file


### Other config options can be found in window.xml

![config](http://puu.sh/o2k4A/24737d4085.png)

### Dps meter blocking
https://github.com/neowutran/ShinraMeter/wiki/Signature-based-blocking-%28KR-&-JP%29

### Streaming
If you want to do streaming using that tool => "resources/config/window.xml"
`<allow_transparency>false</allow_transparency>`
Note: If you use OBS, use OBS Studio and not OBS classic. https://github.com/neowutran/ShinraMeter/issues/141#issuecomment-233786671

### Notify
You can notify ppl (popup + sound) with "@Name". 
Ex: @Yukikoo

Starting with V1.32: You can notify everyone with "@@" (working only for party, guild, raid, and private channels)


### VPN/Proxy
If you are using a VPN/Proxy solution:
- **Use raw socket mode**

**Most VPN/Proxy solutions should work without further configuration after v 1.20**

If your VPN/Proxy is not working - 
- Add a line in resources/data/servers.txt

Example: if you use a VPN to go to KTera:

`xxx.xxx.xxx.xxx KR  VPN`

(Of course, replace xxx.xxx.xxx.xxx by the IP of your VPN. You can find, which one Tera.exe is connecting in resource manger).
Notice 2 spaces between region and server name

## Calcul
### DPS
dps = player_total_damage / (team_last_hit - team_first_hit)
personal dps (when you put the mouse over the dps) = player_total_damage / (player_last_hit - player_first_hit)
### Crit rate
global_crit_rate = if(player_is_healer){
return player_heal_crit_rate
}
return player_dps_crit_rate

## Coming soon
- DONE: Add timestamp for each skill. 
Problem => doing that will result in a huge increase of RAM needed. with V0.58, the shinra meter use ~45Mo of RAM. With that new feature, I expect it will be something like between 100 and 150Mo of RAM after few run.
- DONE: Gl0 request (see teratoday). I need a timestamp on each skill to make it work
- DONE: Consumable & buff detection. I need a timestamp on each skill to make it work
- DONE: Maybe a website with the result of each boss, to be able to share data globally.
- DONE: Death detection & death / alive uptime
- DONE: Export data to file
- DONE: Timed DPS graph, with consumable, buff and endurance debuff (that will be another project, web project)
- DONE: Switch internal datastorage to inmemory sqlite DB + datastorage refactoring (perf expected: http://stackoverflow.com/questions/1711631/improve-insert-per-second-performance-of-sqlite). -- interesting thing to check: test the perf if we replace the sqlite inmemory DB by a just linq lists
- DONE: In case of CPU pb, remove all the previous encounter, except the current one
- DONE: Add option to choose the number of players displayed
- DONE: Add scrollbar to main windows if the number of played displayed is too big
- DONE: Add filter options for raw skills display 
- DONE: Add WPF notifi icon / Add full settings form 
- DONE: Add notificaiton on whisper & when name mentionned
- DONE: Add notification on trading request
- DONE: Add notification when IM success
- WIP waiting for testers -- need many tests: detect back crit/ front crit / side crit etc. Position detection. 
- WIP gl0: debug "stop counting" issue
- TODO: speedhack detection system 
- TODO: Add gathering log to be able to detect bot
- TODO: Add option to keep only the last X encounter 
- TODO: Add option to keep only the encounter done in the last X minutes
- TODO: plugin system(add event, listener etc). Basic example: https://code.msdn.microsoft.com/windowsdesktop/Creating-a-simple-plugin-b6174b62  -- No idea on how to do this properly
                                                                            
## Dev
![threadArchi](http://puu.sh/mT5OA/ca604794b9.png)

