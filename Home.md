# How to use

## Download
https://neowutran.ovh/updates/?C=M;O=D

## Prerequisite

1. 4.6 .Net framework (so, need Windows 7sp1 or newer)
2. Download **Latest version of meter** from the link above, unpack it somewhere. Better to something like `d:\games\`, not to desktop, or you may mess up firewall rule later.
3. Network part: 

    3.1 Install [Npcap](https://nmap.org/npcap/) ([source of the project](https://github.com/nmap/npcap/releases)), check "winpcap compatible mode" in installer.

* Start ShinraMeter.exe, login to Tera. Meter should detect server, change tray icon to guild icon of your logged in character, and count damage.

    **If it doesn't work in this setup (no server name in tray icon tooltip/no guild icon/no damage counted)** :

    3.2.1 Uninstall npcap (probably it doesn't support your network connection type - so it useless for you)

    3.2.2 [Add firewall exception](https://github.com/neowutran/ShinraMeter/wiki/Window-firewall)

    3.2.3 Edit window.xml, set `<winpcap>false</winpcap>`

* Meter should be working now, if not - you've done something wrong (edited wrong copy of window.xml, added firewall rule for the wrong copy of meter, used bad path in the rule (there shouldn't be %Desktop% or similar macro in it), or you are using outdated version of meter).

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


## Functionality
* Copy/Paste dps to system clipboard
* Paste system clipboard to the game
* Reset dps
* Encounter filter
* Auto switch filter for boss
* Skills 
* Notify system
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

###Examples

Example 1: 
Your teammate "TOTO" took a DOT from Darkan. Your DPS meter is NOT ABLE to count the damage TOTO took from the darkan's DOT

Example 2: The priest of your group use a mana charge. Your DPS meter will be able to see the mana charge affecting you. It will NOT BE ABLE to see the amount received by your teammate. 

Example 3: Your are the priest of the group, you use a mana charge. Your DPS Meter will be able to see the amount of mana received by everyone. 
  
## My meter crashed, what should I do? 
If the dps meter crashes, you will see a small pop-up, who tell you something like "error found". 
That will write technical data about the crash in the file "error.log". Send me the content of this file, and I will be able to fix the problem.

## Basic usage
* Execute "ShinraMeter.exe"
 
* Launch the game
* Go dps something

![First damage](http://puu.sh/o2jQC/355ccd3450.png)

(the data are: total damage percentage, dps, crit rate, number of hit received, damage received)
* Its working !!
* Double click on healers crit% to switch between heal crit%(green) and damage crit%(coral).
Double click on DD crit% to switch between crit%(coral) and crit damage rate%(orange).
* Double click on timer to see estimated time left to kill the boss.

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
You can filter your encounter by boss.
Filter switches to next boss when you hit him automatically.

## System tray icon 

![system tray](http://s22.postimg.org/dadk7bljl/tray.png)


## The "clock" button

Clock button disabled (default): 
The dps meter will count only skill against a specific boss entity. 
Example: When you fight Darkan, the dps meter will only count Darkan itself and not the ghosts

![ek1](http://puu.sh/o2jQC/355ccd3450.png)

Clock button activated: 
The dps meter will count every entity you fought during the boss fight. 
Example: When you fight Darkan, the dps meter will count Darkan + the ghosts

![ek2](http://puu.sh/o2k1Z/e7e5eb5e18.png)

## Config file
If your config folder is empty, just run the dps meter & close it, that will create the config file 

## Configuring HotKeys
To be able to reset, copy the dps & paste it to the game, you must configure the hotkeys. 
The file you need to edit can be found here => resources/config/hotkeys.xml

List of key name available: 
https://msdn.microsoft.com/en-us/library/system.windows.forms.keys%28v=vs.110%29.aspx

example of encounter templates:
```
    <copy>
      <ctrl>True</ctrl>
      <shift>False</shift>
      <window>False</window>
      <key>End</key>
      <string>
        <header>Damage Taken @ {encounter} {timer}:\</header>
        <content>[{class}] {name}: Hits: {hits_received} = {damage_received}; Death {deaths} = {death_duration} Aggro {aggro} = {aggro_duration}\</content>
        <low_dps_content>[{class}] {name}: Hits: {hits_received} = {damage_received}; Death {deaths} = {death_duration} Aggro {aggro} = {aggro_duration}\</low_dps_content>
        <low_dps_threshold>4</low_dps_threshold>
        <footer></footer>
        <order_by>hits_received</order_by>
        <order>descending</order>
      </string>
    </copy>
    <copy>
      <ctrl>False</ctrl>
      <shift>True</shift>
      <window>False</window>
      <key>End</key>
      <string>
        <header>Damage Done @ {encounter} {timer} {partyDps} {enrage}:\</header>
        <content>[{class}] {name}: {damage_percentage} ({damage_dealt}) | Crit: {crit_rate} | {global_dps}\</content>
        <low_dps_content>[{class}] {name}: {debuff_list}\</low_dps_content>
        <low_dps_threshold>4</low_dps_threshold>
        <footer></footer>
        <order_by>damage_percentage</order_by>
        <order>descending</order>
      </string>
    </copy>
```

Available commands in `<header>` and `<footer>` lines: `{encounter}` (boss name), `{timer}` (fight time), `{partyDps}`, `{enrage}` (enrage uptime).

Available commands in `<content>` line: `class`, `{name}`, `{fullname}`, `{damage_received}`, `{damage_percentage}`, `{damage_dealt}`, `{dps}`, `{global_dps}`, `{damage_received}`, `{hits_received}`, `{aggro}` (aggro take counter), `{aggro_duration}`, `{deaths}`, `{death_duration}`, `{biggest_crit}`, `{crit_rate}`, `{crit_rate_heal}`, `{interval}`, `\` (new line symbol), `{slaying}` (hp<50% uptime), `{crit_damage_rate}` (% of damage done by crits).

Since 1.63 you can use `{debuff_list}` (list of debuffs, applied to the boss by player's class, you should use it only in last position, cause it can be very long, and probably only in `<low_dps_content>` line - different template for low dps player (usually supports), that accepts the same macro as `<content>`. Also there is `<low_dps_threshold>` value, that set threshold to switch between templates (default 4 = 4%).
You can use `{debuff_list}` in header/footer.

You can limit player name length in paste string using `limit_name_length`.


You can also see that is you press "Shift" + "End", you will copy to the system clipboard & paste the dps

Be careful, this file is not fool proof. 

The default hotkey are: 

reset => Suppr / Del

reset current encounter => Ctrl + Suppr / Ctrl + Del

paste dps => shift + end

paste damage received => ctrl + end

paste system clipboard => home

switch click through => ctrl + page up

Example of copy paste:
DPS:

![example copy/paste](http://puu.sh/mUbWb/cad883992e.png)

Damage taken:

![example copy/paste2](http://puu.sh/mUbWs/0d925e7615.png)

Raw clipboard: 

![example copy/paste3](http://puu.sh/mUbWC/b24f1a707d.png)

### Configuring DB language
You can change DB language by editing the file "resources/config/window.xml".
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

### Configuring UI language
You can change UI language by editing the file "resources/config/window.xml".
`<ui_language>Auto</ui_language>`, use [Language Culture Name](https://msdn.microsoft.com/en-us/library/ee825488(v=cs.20).aspx) or Auto. Auto = use system locale.
If we have no translation for specified language - fallback to en-US.

### Configuring Opacity
You can change the opacity by editing the file "resources/config/window.xml"

### Configuring meter windows size
You can change the scale by editing the file "resources/config/window.xml"

### Excel export
In window.xml => `<excel>true</excel>`
Once you have done this, when you kill a boss, a excel file will be stored by default in `My Documents/ShinraMeter/`
You can change the save path by edition "excel_save_path" in the 'resources/config/window.xml' config file


### Other config options can be found in window.xml

![config](http://puu.sh/o2k4A/24737d4085.png)

### Dps meter blocking
https://github.com/neowutran/ShinraMeter/wiki/Signature-based-blocking-%28KR-&-JP%29

### Streaming
If you want meter to show up on a stream as separate window source - disable transparency by changing option to `<allow_transparency>false</allow_transparency>` in ./resources/config/window.xml

Note: If you use OBS, use OBS Studio and not OBS classic. https://github.com/neowutran/ShinraMeter/issues/141#issuecomment-233786671

### Notify
You can notify ppl (popup + sound) with "@Name". 
Ex: @Yukikoo

You can notify everyone with "@@" (working only for party, guild, raid, and private channels)

### Events 
config files are stored in config/events/

https://github.com/neowutran/ShinraMeter/wiki/Events

Ask on discord if you have questions. A bit lazy to write a full doc for that  

### Discord connector
Send data about guild quest in a discord channel. 

Example result: 

![discord Example 1](http://s22.postimg.org/8x8jc9ikx/2016_09_28_23_18_32_guild_infos.png)
![discord Example 2](http://s22.postimg.org/foyyf47kh/2016_09_28_23_19_22_guild_quests.png)

How to configure: In the window.xml config file, add: 

    <discord>
         <login>Discord@email.address</login>
         <password>DiscordPassword</password>
 	    <guilds>
 	            <YourGuildServerName_YourGuildName>
 			    <guild_infos_channel>DiscordChannelId</guild_infos_channel>
 			    <guild_quests_channel>DiscordChannelId</guild_quests_channel>
 			    <server>DiscordServerId</server>
 		    </YourGuildServerName_YourGuildName>
 	    </guilds>
    </discord>

example:

    <discord>
        <login>XYZ@XXXXX.com</login>
        <password>1234567890</password>
	    <guilds>
		    <killian_redrum>
			    <guild_infos_channel>228900710643793920</guild_infos_channel>
			    <guild_quests_channel>228900710643793920</guild_quests_channel>
			    <server>214778491776794624</server>
		    </killian_redrum>
	   </guilds>
    </discord>

If your ServerName or GuildName have spaces - just skip them.

To get server & channel id, look at the url ( discordapp .com/channels/ServerID/ChannelId ): 

![serverId_channelId](http://s22.postimg.org/ws1qamo9d/2016_09_28_23_50_26_general.png)

USE A DEDICATED CHANNEL. 
THE FILE MUST BE ENCODED IN UTF-8.

Data will be updated when you open the guild windows, tab "guild quest"

To configure the text sent to discord, you need to edit window.xml (run the meter once, close it, and option will be available in config file)


#### Parameters for `<guild_infos_text>`: 

{guild_guildname}, {guild_gold}, {guild_creationtime}, {guild_lvl}, {guild_master}, {guild_size}, {guild_xp_to_next_level}, {guild_current_xp}, {guild_next_level_xp}, {guild_number_accounts}, {guild_number_characters}, {guild_number_quest_done}, {guild_total_number_quest}, {guild_number_quest_remaining}, {gold_label}, {xp_label}, {active_quest}

#### Parameters for `<reward_content_text>`

{reward_name}, {reward_amount}

#### Parameters for `<target_content_text>`

{target_current_count}, {target_total_count}, {target_remaining}, {target_name}

#### Parameters for `<quest_infos_text>`

All the parameters from `<guild_infos_text>` +

{quest_guildname}, {quest_type}, {quest_size}, {quest_time_remaining}, {quest_is_bam_quest}, {targets}, {rewards}

#### Parameters for `<no_active_quest_text>`

All the parameters from `<guild_infos_text>` +
{no_quest_text}

### Inspect

When someone apply to your party, the text "/inspect Name_of_the_player_Applying" is saved to your clipboard.
So you can directly paste & inspect the player. (default paste hotkey is "Home", may be changed in ./resources/config/hotkeys.xml)

You can activate or deactivate this option in the options window.


### VPN/Proxy
If you are using a VPN/Proxy solution:
- Use raw socket mode

or (starting from V1.59)
- Use [npcap v10 r14](https://github.com/nmap/npcap/releases/tag/v0.10-r14) or newer, check option `Support looback traffic ("Npcap loopback adapter will be installed")` in installer.


**Most VPN/Proxy solutions should work without further configuration after V1.20**

If your VPN/Proxy is not working - 
- Add a line in config/server-overrides.txt

Example: if you use a VPN to go to KTera:

`xxx.xxx.xxx.xxx KR VPN`

(Of course, replace xxx.xxx.xxx.xxx by the IP of your VPN. You can find, which one Tera.exe is connecting in resource manger).
                                         
## Dev
![threadArchi](http://puu.sh/mT5OA/ca604794b9.png)

