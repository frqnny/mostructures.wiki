## Config
We do not have a config screen as it would be too heavy, so go to 
`[Minecraft Directory; .minecraft]/config/mostructures.json5`
## Options
Our config does not currently match our structure categories in the structure screen. All of them are true by default.
Here is a list of structures each toggle controls. 
{ 
	// Disables all features that spawn in the air but does not include air structures such as the floating castle.
	### "generateAirFeatures": true,
- Air Balloons
- Airplanes
	// Generates all structures on the overworld, such as the Barnhouse or the floating castle.
	### "generateOverworldStructures": true,
-
	// Generates land features in the overworld, which are not structures.
	### "generateLandFeatures": true,
- Dead Tree
- Desert Atrium
- Boulders
- Lamppost
	// Generates structures in the nether, such as the nether lamppost or the Piglin Outpost.
	### "generateNetherStructures": true,
- Piglin Bastion
	// Generates all ocean features
	### "generateOceanFeatures": true,
- Ships
- Volcanic Vents
	// Generates all beach features
	### "generateBeachFeatures": true
-Villager Moai
}