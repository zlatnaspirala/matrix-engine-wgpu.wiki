
1. Separate simulation layers

 
Layer | Responsibility | Update Frequency
-- | -- | --
NavMesh | Gives path waypoints [x,y,z] | On destination change
Movement | Moves along path (followPath) | Per frame
Collision Resolver | Prevents overlap between units | Per frame
Networking Sync | Shares positions/paths | Per tick (~100ms)

 


This means followPath just sets desired positions, and collision will adjust them before applying.
