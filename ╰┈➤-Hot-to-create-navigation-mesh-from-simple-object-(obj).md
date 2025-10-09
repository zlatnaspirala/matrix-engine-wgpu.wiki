Find whole code at RPG examples folder. I use blender but any 3d modeling program.
I took floor(ground) mesh and I duplicated into blender scene and sub divine it 3x maybe 4x. 
Simple export as obj. 


Simple rule : Empty space is not allowed walking space, where mesh plane exist that allowed paths...


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b0d4a0d0-a84b-460a-9bb0-daec859b3bfd" />




I use tool script 
<pre>
node gen-nav-mesh.js some.obj
</pre>

after executing you will get `navmesh.json` file.
navMapPath is path to the navMesh.json file.
We fetch it simple to read it.

<pre>
  const response = await fetch(navMapPath);
  const navData = await response.json();
  const nav = new NavMesh(navData, {scale: [10, 1, 10]});
</pre>

### Note 
 - NavMesh must be scaled with same values as scene object.
 - map-1.obj must be very similar in reference but you can add more stuff like stone on edges (to make your map nice looking) etc.


<pre>
import {downloadMeshes} from "../../../src/engine/loader-obj.js";
import NavMesh from "./nav-mesh.js";

export class MEMapLoader {

  async loadNavMesh(navMapPath) {
    return new Promise(async (resolve, reject) => {
      try {
        const response = await fetch(navMapPath);
        const navData = await response.json();
        const nav = new NavMesh(navData, {scale: [10, 1, 10]});
        resolve(nav);
      } catch(err) {
        reject(err);
        throw err;
      }
    })
  }

  constructor(MYSTICORE, navMapPath) {
    this.core = MYSTICORE;
    this.loadNavMesh(navMapPath).then((e) => {
      console.log('navMap loaded...', e);
      this.core.RPG.nav = e;
      this.loadMainMap(); // <-- FIXED
    });
  }

  onGround(m) {
    this.core.addMeshObj({
      position: {x: 0, y: -5, z: -10},
      rotation: {x: 0, y: 0, z: 0},
      rotationSpeed: {x: 0, y: 0, z: 0},
      texturesPaths: ['./res/meshes/blender/cube.png'],
      name: 'ground',
      mesh: m.cube,
      physics: {
        enabled: false,
        mass: 0,
        geometry: "Cube"
      },
      raycast: {enabled: true, radius: 1.5}
    });
    // this.core.lightContainer[0].position[1] = 25;
  }

  loadMainMap() {
    downloadMeshes({cube: "./res/meshes/maps-objs/map-1.obj"}, this.onGround.bind(this), {scale: [10, 1, 10]});
  }

}
 </pre>


📍🗺️ NavMesh format (standard):

<pre>
{
  "vertices": [
    [
      -54.556435,
      0,
      54.556435
    ], ....

  "polygons": [
    {
      "indices": [
        407,
        639,
        1516
      ],
      "neighbors": [
        1307,
        2611,
        2613
      ]
   }, ....
  ]
   
</pre>





