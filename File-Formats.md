# File Formats
## `vars/gamestate.json`
* ALL FILES IN `vars/` ARE AUTOMATICALLY GENERATED AND CHANGES WILL BE OVERWRITTEN
* A JSON dictionary with 2 spaces for indentation. 
* The keys are as follows:
  * `bots`
  * `ports`
  * `coin_map`
  * `self`
  * `start_time`
  * `time_left`
  * `commentary`

## `node/layout_template.txt`
* A rectangular 2D array consisting of the following characters:
  * `#` - A wall. Bots cannot pass directly through walls, but can move diagonally through gaps in walls
  * ` ` - Empty space. Bots move freely through, and all empty spaces are valid coin-spawning locations
  * `0` - Placeholder for a port. The judge system will randomly populate these with ports before the game starts
  * `_` - Bot spawning location. Used to determine where any new bots will spawn in.
* For example:
```
######################
#                    #
# 0                0 #
#                    #
#                    #
#                    #
#                    #
#                    #
#                    #
#                    #
#  ________________  #
#  ________________  #
#                    #
#                    #
#                    #
#                    #
#                    #
#                    #
#                    #
# 0                0 #
#                    #
######################
```

## `bots/<STUDENT_NUMBER>/data.json`
* A JSON dictionary with 2 spaces for indentation. 
* This should be identical to `vars/gamestate.json` except with the following removed: 
  * `self`
  * `commentary`
  * Every bot in `bots` that is not the same as <STUDENT_NUMBER>
* For example:
```
{
  "bots": {
    "KNXBOY001": {
      "student_number": "KNXBOY001",
      "default_icon": "K",
      "coins": {
        "knxboy001": 0,
        "mshstu001": 0
      }
    }
  },
  "ports": {
    "1": "MSHSTU001"
  },
  "coin_map": {
    "knxboy001": "k"
  },
  "start_time": "2020-04-06T16:50:01.998980",
  "time_left": "1439:58",
}
```


## `<TIMESTAMP>.json`
* A JSON dictionary with 2 spaces for indentation. 
* This should be identical in every way to `bots/*/data.json`, as it is used to build up the bot's data.json when a new bot is added to the node

