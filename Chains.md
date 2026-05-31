Chains in RE Engine are used to give physics to objects like clothing, accessories, tails, etc. The newer engine versions have two chain file formats (.chain and .chain2) but apart from some minor differences, the data and logic seems mostly the same between both. The chain2 format seems to be used primarily for clothing parts while .chain is used for hair and various scene meshes.

Editing of chain files is supported by opening the main mesh that the chain will be attached to and then selecting or creating a chain file from the Chain toolbar item. Chains require separate chain specific bones to function - these bones are usually named in the format "name_00, name_01, ..., name_end" and they should all be oriented upwards. These bones must also not be present in the .fbxskel file, otherwise the chain won't work on them.

## Basic overview
**Groups** are the main thing to edit. Each group represents a singular chain group each with at least two **chain nodes** (bones). The group holds some parameters common between all of its nodes, and the individual nodes also have some parameters to affect their physics behavior. 

**Collisions** can be used to make the chain collide with the rest of the body instead of going through by attaching custom collisions to any of the bones.

**Chain Links** can be used to link chain groups together so they move in unison.

**Chain settings** are another set of common parameters that can be shared between multiple chain groups, each group needs to have a valid setting.

**Wind settings** are also optionally available to modify how a chain behaves when interacting with wind.

The most important fields are usually at the top of each of the data structures.