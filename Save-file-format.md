Every entry is separated by a ","

## Entries First line (World settings)
**SaveVersion** - This is the version that is was saved in (and thus the format of this file)

**OwnerID** - What the ID of the owner used to be (So the player continues from the same perspective)

**CampainmapID** - If this was a campaign map (Leave '0' if it wasn't) this will complete the mission when done

**YYYY-MM-DD_hh:mm** - This is just a timestamp when it was saved

**github.com/jellewie/Unity-Gnorts** - This is a hardcoded URL for when the save is shared on the internet or such


## Entries second part (buildings / structures)

**BuildingName** - This is the name of the building in the game

**X coord** - The X cordinate of the building

**Y coord** - The Y cordinate of the building

**Z coord** - The Z cordinate of the building

**Rotation** - The rotation in degrees (0-90-180-270)

**Active** - If the building is active (not sleeping)

**SelectedOption** - Which option is selected (gate is open/closed)

**Health** - The amount of health (left) of the building

**OwnerID** - To which player this building belongs to

# Version history:
- V1 Initialized the save format 

# Example:
1,0,0,2018-10-15_20:43,github.com/jellewie/Unity-Gnorts

Stone_Wall_Spiked,0,0,-40,0,False,0,100,0

Stone_Wall_Spiked,1,0,-39,0,False,0,100,0

Stone_Wall_Spiked,2,0,-38,0,False,0,100,0

Stone_Wall_Spiked,3,0,-37,0,False,0,100,0