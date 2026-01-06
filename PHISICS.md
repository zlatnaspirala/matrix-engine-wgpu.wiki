## Physics in matrix-engine-wgpu

Connections with physics world and scene world is name of object (I don't wanna inject)
 `app.matrixAmmo.getBodyByName(name)`


```js
physicsPlayground.canvas.addEventListener("ray.hit.event", (e) => { 
  console.log('ray.hit.event detected', e.detail);
  const body = app.matrixAmmo.getBodyByName(e.detail.hitObject.name);
  body.setAngularVelocity(new Ammo.btVector3(0, 9, 9)) 
});
```


## Basic AMMOJS operations


🔥 1. Impulses vs Velocities (big difference)

You’re currently doing:

body.setAngularVelocity(new Ammo.btVector3(0, 9, 9))


That teleports rotational state every frame you call it.

More physical and fun is impulses.

Linear impulse (shoot / punch / explosion)
const impulse = new Ammo.btVector3(0, 5, -10);
body.applyCentralImpulse(impulse);

Angular impulse (spin kick)
const torque = new Ammo.btVector3(0, 10, 0);
body.applyTorqueImpulse(torque);


💡 Use:

velocity → “control”

impulse → “interaction”

For ray hits → always impulse.

🎯 2. Ray → impulse direction (real FPS feel)

Right now you just spin randomly.
Instead, use ray direction from your hit event.

Assuming your event has:

e.detail.rayDirection // vec3

const dir = e.detail.rayDirection;
const strength = 20;

const impulse = new Ammo.btVector3(
  dir[0] * strength,
  dir[1] * strength,
  dir[2] * strength
);

body.applyCentralImpulse(impulse);


🔥 This instantly feels “AAA-level”.

🧲 3. Activation & sleeping (VERY important)

Ammo bodies go to sleep.
Ray hits often do nothing unless you wake them.

Always wake before interaction
body.activate(true);


Put this before impulses.

⚖️ 4. Mass, friction, restitution (material system)

You can do engine-level materials without coupling.

Example presets
PhysicsMaterials = {
  metal: { friction: 0.4, restitution: 0.1 },
  rubber: { friction: 1.0, restitution: 0.9 },
  ice: { friction: 0.01, restitution: 0.0 }
};


Apply once:

body.setFriction(mat.friction);
body.setRestitution(mat.restitution);


💡 Later your node system can just say:

“Set material = rubber”

🧠 5. Constraints (THIS is where Ammo becomes fun)

No rendering changes needed.

Hinge (door, wheel)
const hinge = new Ammo.btHingeConstraint(
  bodyA,
  bodyB,
  pivotA,
  pivotB,
  axisA,
  axisB,
  true
);
world.addConstraint(hinge, true);


Use cases:

doors

rotating traps

flippers (Pinball 👀)

Slider (elevator, drawer)
const slider = new Ammo.btSliderConstraint(bodyA, bodyB, frameA, frameB, true);
slider.setLowerLinLimit(0);
slider.setUpperLinLimit(5);
world.addConstraint(slider);

💥 6. Area forces (explosions, gravity fields)

Pure engine feature, zero scene pollution.

explode(position, radius, strength) {
  for (const body of this.bodies) {
    const p = body.getWorldTransform().getOrigin();
    const dx = p.x() - position[0];
    const dy = p.y() - position[1];
    const dz = p.z() - position[2];

    const dist = Math.sqrt(dx*dx + dy*dy + dz*dz);
    if (dist > radius) continue;

    const force = strength / (dist + 0.1);
    body.activate(true);
    body.applyCentralImpulse(
      new Ammo.btVector3(dx*force, dy*force, dz*force)
    );
  }
}


💣 You now have explosions.

🧩 7. Collision callbacks (event bridge for nodes)

Ammo has contact manifolds.

Engine-level:

const dispatcher = world.getDispatcher();
const numManifolds = dispatcher.getNumManifolds();

for (let i = 0; i < numManifolds; i++) {
  const manifold = dispatcher.getManifoldByIndexInternal(i);
  if (manifold.getNumContacts() > 0) {
    const bodyA = Ammo.castObject(manifold.getBody0(), Ammo.btRigidBody);
    const bodyB = Ammo.castObject(manifold.getBody1(), Ammo.btRigidBody);

    this.emit("physics.collision", {
      a: bodyA.name,
      b: bodyB.name
    });
  }
}


🔥 This maps perfectly to your node graph later.

🧱 8. Kinematic bodies (player, moving platforms)

Instead of forces:

body.setCollisionFlags(
  body.getCollisionFlags() | 2 // CF_KINEMATIC_OBJECT
);
body.setActivationState(4); // DISABLE_DEACTIVATION


Then move via transform:

body.getWorldTransform().setOrigin(
  new Ammo.btVector3(x, y, z)
);


💡 Ideal for:

camera body

animated platforms

scripted motion