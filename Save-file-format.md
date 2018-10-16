# [Savename] as a folder
The Savename is all in lowercase, has no "." (dots) in it, and has no spaces in front or at the end
## [Savename] / Buildings
Every entry is separated by a ","
### Entries First line (World settings)
* **SaveVersion** - This is the version that is was saved in (and thus the format of this file)

* **OwnerID** - What the ID of the owner used to be (So the player continues from the same perspective)

* **CampainmapID** - If this was a campaign map (Leave '0' if it wasn't) this will complete the mission when done

* **YYYY-MM-DD_hh:mm** - This is just a timestamp when it was saved

* **github.com/jellewie/Unity-Gnorts** - This is a hardcoded URL for when the save is shared on the internet or such


### Entries second part (buildings / structures)

* **BuildingName** - This is the name of the building in the game

* **X coord** - The X cordinate of the building

* **Y coord** - The Y cordinate of the building

* **Z coord** - The Z cordinate of the building

* **Rotation** - The rotation in degrees (0-90-180-270)

* **Active** - If the building is active (not sleeping)

* **SelectedOption** - Which option is selected (gate is open/closed)

* **Health** - The amount of health (left) of the building

* **OwnerID** - To which player this building belongs to


## [Savename] / World
Not Yet Implemented

## [Savename] / Graph
Not Yet Implemented

# Version history:
- V1 Initialized the save format 

To update from pre-version to V1; add ",0" to each line
- V2 Added a format to be able to add world data

To update From V1 to V2; Rename the file "Buildings" and move it into a folder with the old name in lowercase with no dots in it and has no spaces in the front ot ar the end.

# Examples:
## testsave/Buildings
1,0,0,2018-10-15_20:43,github.com/jellewie/Unity-Gnorts

Stone_Wall_Spiked,0,0,-5,0,False,0,100,0

Stone_Wall,1,0,5,0,False,0,100,0