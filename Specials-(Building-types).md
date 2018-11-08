# FirstFree (Boolean)
if true the first building is free

# BuildType (byte)
1. Wall (Can move up and down, min 2 blocks high)
2. SpikedWall (Can move up and down, min 4 blocks high)
3. Stair (Will move up and down by its surroundings)
4. FireBasket (Can only be built on top of: Stone_Wall || Stone_Gate || Stone_Tower)
5. ReplaceWall (can replace walls when building)
6. Bridge (Can only be placed against the front of a gate)

# SpecialClick (byte)
1. Gate(gate status)
2. Keep(tax rate) Default:3-no tax
3. Ox_Transport(only move this resource) 254 = not set yet
4. Lumberjack_Hut || Stone_Quarry || Iron_Mine(How to move the products)
5. Granary(Rations)[also Needs a new window] See whats in the Granary - ? ban certain food to be consumed?
6. Armory[Needs a new window] See whats in the Armory
7. Barracks[Needs a new window] Build troops(with auto buy tools option)
8. Stockpile[Needs a new window] See whats in the stockpile
9. Trading_House[Needs a new window] 
10. Church[Needs a new window] Bribe/donate

# DestroySpecial (byte)

1. Can hold FireBasket (or ballista) so remove it to [+ Code of 2] (Deconstruct these)
2. Can hold NPC's on top (they should be moved down with damage)
