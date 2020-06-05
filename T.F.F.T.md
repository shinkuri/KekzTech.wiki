# Why did I make this?
Fluid handling can be difficult in modded Minecraft. Extra Cells Fluid Storage Cells are convenient but can introduce severe issues during pack updates. Huge arrays of GT Super Tanks avoid this problem, but having that many machines around can be detrimental for performance. 

The T.F.F.T was made to make dealing with the large variety of fluids used throughout GTNH easier.

# Stats
- Available at HV
- Can hold up to 25 distinct fluids at once
- Capacity per fluid changes depending on parts used in the structure
- Minimum per fluid capacity: 1,260,000L
- Maximum per fluid capacity: 645,120,000L
- Running cost scales with capacity: 32EU/t - 504EU/t
- Toggleable auto-void feature (voids excess fluids when full, only voids fluids already present in the tank)

# Structure
This structure can be assembled in vertical or horizontal direction. 
Dimensions have the format Width x Depth or Width x Height x Depth
## Static blocks
- 5x5 base plate built with T.F.F.T Casings.
- 3x7x3 pillar built with Storage Field Blocks. Tiers can be freely combined.
- 5x7x5 hollow IC2 Reinforced Glass shell around the inner pillar
- 5x5 roof plate built with T.F.F.T Casings
## Controller, Hatches, etc
- The Controller is placed in the center of the roof plate
- Energy and Maintenance hatches can be placed anywhere in the inner 3x3 area of the base or roof plate
- Fluid Input and Output Buses as well as the T.F.F.T Multi I/O Hatch can be placed anywhere in the structure
as long as they touch the Storage Field Block pillar with one of their sides

# T.F.F.T Multi I/O Hatch
This is probably the most important piece of the structure. The Multi I/O Hatch allows access to all 25 fluids from a single location. You can use it to gain information about all stored fluids, connect a pipe collecting fluids from a Distillation Tower, or use it's auto-output feature to make all stored fluids available in a distribution pipe.

The auto-output feature can be toggled with a GregTech screwdriver. Upon activation the hatch will try to output 
(2,000/20,000/200,000)L/s of each fluid into an adjacent fluid pipe or tank. This works particularly well with Ender Fluid Conduits. 

Note on EnderIO Fluid Conduits: Due to the hatch actively outputting fluids, all settings on the extracting fluid conduit will be ignored. However settings on destination connections will still work. If you want to control where your fluids go, you will have to set up filters on each of your destinations instead.