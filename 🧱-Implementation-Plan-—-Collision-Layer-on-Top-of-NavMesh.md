
1. Separate simulation layers

 
Layer | Responsibility | Update Frequency
-- | -- | --
NavMesh | Gives path waypoints [x,y,z] | On destination change
Movement | Moves along path (followPath) | Per frame
Collision Resolver | Prevents overlap between units | Per frame
Networking Sync | Shares positions/paths | Per tick (~100ms)

 


This means followPath just sets desired positions, and collision will adjust them before applying.



function gameTick(core, dt) {
  // 1) your logic that possibly sets new targets via followPath (it can run earlier)
  //    followPath() sets pos.targetX/Z via translateByXZ()

  // 2) update all positions (interpolation step)
  core.allEntities.forEach(e => e.position.update());

  // 3) resolve collisions AFTER positions changed
  core.collisionSystem.update();

  // 4) render / send network updates / animations etc
}

