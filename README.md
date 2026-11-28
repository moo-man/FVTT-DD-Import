# FVTT-DD-Importer
Allows importing Universal VTT map files into FoundryVTT.

![](https://img.shields.io/github/downloads/moo-man/FVTT-DD-Import/latest/uvtt-import.zip?label=Downloads%20%28Latest%20Version%29)

## Supported Applications

The following applications are known to provide Universal VTT exports

- [Arkenforge](https://arkenforge.com)
- [AutoWall](https://autowallvtt.com/)
- [Dungeondraft](https://dungeondraft.net/)
- [DungeonFog](https://dungeonfog.com/)
- [Inkarnate](https://inkarnate.com/)
- [Text to Tabletop](https://www.texttotabletop.com/)

## Usage Instructions

1. Export your map with the Universal VTT option. Exact steps for this vary depending on what application you're using.
2. Go to the Scenes tab in Foundry, click the *Universal Battlemap Import* button.
3. Fill in the Scene name, a path to where the image is to be saved, and the fidelity/offset options.  
  a. **Fidelity**: How many cave walls are used. Far left - less walls, better performance, Far right - more walls, worse performance  
  b. **Offset**: How much to nudge the walls away from the edge.

  If you don't use S3, make sure the storage type is set to User Data and ignore the S3 fields.
