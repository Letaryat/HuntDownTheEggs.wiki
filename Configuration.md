Here you can find information how to properly setup config file for this plugin!
First you need to install this plugin, restart the server for config to generate and then you can set it up! After setting up all the information remember to restart the server again!

This plugin have a basic configuration that is not that hard but here everything will be explained.

# Config example
```
{
  "EggRootFlag": "@egg/root",
  "EggModel": "models/chicken/chicken.vmdl",
  "EggAnimation": "challenge_coin_idle",
  "EggModelHeight": 0,
  "EggModelScale": 1,
  "DBHost": "MySQLHost",
  "DBPort": 3306,
  "DBUsername": "MySQLUserName",
  "DBName": "DatabaseName",
  "DBPassword": "DatabasePassword",
  "DeathMode": true,
  "SearchMode": true,
  "SpawnDeathEggOnVictim": true,
  "ChanceToSpawn": 100,
  "RemoveOnFind": true,
  "SpawnPlacedEggsOnce": true,
  "ReceivePrize": true,
  "PresentTypes": {
    "common":{
      "chance": 70,
      "color": "Green",
      "rewards": {
        "Punkty sklepu": "css_addpoints {USERID} 1337",
        "Vip": "css_addvip {STEAMID64}"
      }
    },
    "rare": {
      "chance": 25,
      "color": "Blue",
      "rewards": {
        "Rare Present": "say RARE present! {USERID}",
        "Give points": "css_givepoints {USERID} 250"
      }
    },
    "legendary": {
      "chance": 5,
      "color": "Gold",
      "rewards": {
        "zajebisty": "say ale jestem zajebisty lololololo",
        "Banicja lololol": "css_ban {USERID} 1h"
      }
    }
  },
  "Glowing": true,
  "GlowingColor": "Green",
  "GlowingRange": 1500,
  "Debug": true,
  "ConfigVersion": 1
}
```

## Config explanations
### EggRootFlag (string)
This is a flag that allows players with that flag for a different permissions such as:
- css_eggplace (Allows a player to generate a egg where he is standing),
- css_tpegg (Teleports player to a present using ID of a egg),
- css_removeegg (Removes egg using id of an egg),
- css_reloadeggs (Reloads eggs on the map),
- css_placingMode (This command turn off ability to pick up presents by any players),
### EggModel (string)
This is a model that can be custom using Multiaddonmanager or just use any model that game offers.
### EggAnimation (string)
Animation for a model. Can be empty.
### EggModelHeight (float)
Sometimes some models by default might be in the ground so if someone would have a problem with that, this variable adds +VALUE to absorigin.Z of a model.
### EggModelScale (float)
Change size of a model.
### DBHost & DBPort & DBUsername & DBName & DBPassword
Setup your MySQL database credentials for plugin to store all information about the players and their eggs.
### DeathMode (bool)
If eggs should be spawned when player kills another player. Can be true or false.
### SearchMode (bool)
Turn off searching for eggs mode. Can be true or false.
### SpawnDeathEggOnVictim (bool)
If eggs that are spawned after death should be spawned where Victim died (true) or where Attacker is standing (false).
### ChanceToSpawn (float)
If eggs are spawning after death, set up a chance for them to spawn. As in this example there is 100% chance for egg to spawn after kill.
### RemoveOnFind (bool)
If eggs that are placed by admin should be removed after being picked up by a player. Can be true or false.
### SpawnPlacedEggsOnce (bool)
It needs "RemoveOnFind" turned on to work properly. After player picks up the egg, it won't respawn untill map change. 
### ReceivePrize (bool)
If players should receive prize after picking up the egg. Can be true or false.
### PresentTypes
This is a place where you want to setup the rarity of each present and what command should be executed when player picks up egg. 
```
    "common": //Name of a rarity {
      "chance": 70, // Percentage of chance to get it
      "color": "Green", // Color on chat
      "rewards": { // Rewards
        "Punkty sklepu" //Name of a reward : "css_addpoints {USERID} 1337", // Command that is being executed by the server
        "Vip": "css_addvip {STEAMID64}"
      }
    },
```
Strings that can be replaced:
**{USERID}, {STEAMID}, {STEAMID3}, {STEAMID64}, {NAME}, {SLOT}**

### Glowing (bool)
If eggs should glow. Can be true or false.
### GlowingColor (string)
Which color glow should be. If empty or color does not exist it will be green.
### GlowingRange (int)
Range of glow that will be seen by players
### Debug (bool)
Debug mode. Can be true or false.

## Translations
It is worth bearing in mind that this plugin have "dynamic" translations for reward descriptions. To create one, you need to add in lang/file.json a new translation. As for example of this config we will create a description for a **Common** reward with name **Punkty sklepu**:
In en.json at the end of the translation file I will add:
```
"recievedDesc.**Punkty_sklepu**": "Example of custom description that player will see"
```
We are adding a new row with beginning **"recievedDesc."**, then adding the name of the reward. If reward have a space between words we need to add **_** between those words. 
