
Minimum usage example:
Everything else is just variations of the same three lines — new CameraPath, setPath, play.

```js

const cam = app.getCamera();

const introPath = new CameraPath([
  { position: [0,  5, 20], target: [0, 0, 0] },
  { position: [10, 8, 10], target: [0, 1, 0] },
  { position: [0,  4,  0], target: [0, 0, 0] },
], { parameterization: 'arc' });

const cam = new CinematicCamera({ canvas });

cam.setPath(introPath).play({
  speed: 0.3,
  onEnd: () => console.log('done'),
});
```


- With timed keyframes (you control exact seconds per beat):
```js
jsconst cutscene = new CameraPath([
  { time: 0, position: [0,  2, 10], target: [0, 1, 0], fov: Math.PI/3 },
  { time: 3, position: [3,  4,  5], target: [0, 1, 0], fov: Math.PI/4 }, // slow push
  { time: 5, position: [-2, 2,  3], target: [0, 1, 0], fov: Math.PI/6 }, // zoom
  { time: 8, position: [0,  1,  1], target: [0, 1, 0], fov: Math.PI/3 }, // pull back
], { parameterization: 'timed' });

cam.setPath(cutscene).play({ speed: 1 });

Orbit:
```js
const frames = [];
for (let i = 0; i <= 16; i++) {
  const a = (i / 16) * Math.PI * 2;
  frames.push({
    position: [Math.sin(a) * 10, 3, Math.cos(a) * 10],
    target:   [0, 0, 0],
  });
}

const orbit = new CameraPath(frames, { loop: true, parameterization: 'arc' });
cam.setPath(orbit).play({ speed: 0.1, loop: true });
```


```js
const bankTurn = new CameraPath([
  { position: [-10, 3,  0], target: [0, 0, 0], roll: 0    },
  { position: [0,   5, -5], target: [0, 0, 0], roll: 0.4  },
  { position: [10,  3,  0], target: [0, 0, 0], roll: -0.2 },
  { position: [0,   2,  8], target: [0, 0, 0], roll: 0    },
], { parameterization: 'arc' });
```

cam.setPath(bankTurn).play({ speed: 0.25 });
