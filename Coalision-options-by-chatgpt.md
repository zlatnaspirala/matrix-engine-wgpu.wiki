

✅ Option 1 — Simple distance check (best start)

Each time before translateByXZ() or per frame, check if the destination is too close to the other hero.

function isTooClose(a, b, minDist = 0.8) {
  const dx = a.x - b.x;
  const dz = a.z - b.z;
  return (dx * dx + dz * dz) < (minDist * minDist);
}


Then inside your move loop:

const nextX = target[0];
const nextZ = target[2];

// If next step would collide with other hero:
if (isTooClose({x: nextX, z: nextZ}, enemy.position, 1.0)) {
  // Option 1: wait
  setTimeout(moveToNext, 300);
  return;
}

// Otherwise, move
pos.translateByXZ(nextX, nextZ);


👉 This alone gives you a simple avoidance pause — your hero stops until the other one moves away.

✅ Option 2 — Soft repulsion (“slide away”)

If you want them to visually push each other slightly (like in RPGs):

function applySoftPush(a, b, strength = 0.1, radius = 1.0) {
  const dx = a.x - b.x;
  const dz = a.z - b.z;
  const distSq = dx*dx + dz*dz;
  if (distSq < radius * radius && distSq > 0.0001) {
    const dist = Math.sqrt(distSq);
    const push = (radius - dist) * strength;
    a.x += (dx / dist) * push;
    a.z += (dz / dist) * push;
  }
}


Then call this each frame or before translation:

applySoftPush(hero.position, enemy.position);
applySoftPush(enemy.position, hero.position);


That makes them slide around each other smoothly instead of stacking.

✅ Option 3 — Navmesh “reservation”

If your navmesh uses discrete waypoints, you can “reserve” each waypoint:

const reserved = new Set();

function moveToNext() {
  if (idx >= path.length) return;
  const key = `${path[idx][0]}_${path[idx][2]}`;
  if (reserved.has(key)) {
    setTimeout(moveToNext, 200); // wait until free
    return;
  }
  reserved.add(key);
  pos.translateByXZ(path[idx][0], path[idx][2]);
  character.position.onTargetPositionReach = () => {
    reserved.delete(key);
    idx++;
    moveToNext();
  };
}


That’s like each character claiming a tile temporarily.

⚙️ Recommendation

For your case (MatrixEngineWGPU + navmesh movement):

Start with Option 1 (simple distance check) — easy and stable.

Later, you can mix in Option 2 (soft push) for visuals.

If you move on a grid/navmesh with discrete points, Option 3 can prevent overlap completely.


source: chatgpt.com
