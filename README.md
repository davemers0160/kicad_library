# KiCAD Library
Library for KiCAD.  Includes symbols, footprints and 3-D step files

# KiCAD setup
Since this library of symbols, footprints and 3D models is in a repo, it can land anywhere on ones computer.  To prevent issues between pushing updates to components and board design files it is best to use custom environment variables within KiCAD.

## Setup Custom Library paths
1. On the main KiCAD wind go to Preference->Configure Paths
2. Add this variable if it doesn't already exist: CUSTOM_LIBRARY_PATH and set the path to the full locations of the library repository
3. Click OK

## Add the symbols to the list of libraries avaiable for design
1. On the main KiCAD wind go to Preference->Manage Symbol Libraries
2. Select the folder icon on the bottom
3. Select the symbols.kicad_sym file in the repo and click OK
4. KiCAD should automatically fill in the path shortcut and look like: ${CUSTOM_LIBRARY_PATH}/symbols.kicad_sym in the Library Path column

## Add the footprints folder to the list of libraries avaiable for design
1. On the main KiCAD wind go to Preference->Manage Footprint Libraries
2. Select the folder icon on the bottom 
3. Select the footprints.pretty folder in the repo and click OK
4. KiCAD should automatically fill in the path shortcut and look like: ${CUSTOM_LIBRARY_PATH}/footprints.pretty in the Library Path column
