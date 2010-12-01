## a single chunk

With the help of GeometryUtils.merge we're able to consolidate what's usually many thousands of distinct meshes/objects into a singe 'chunk'. Doing so reduces the number of draw calls necessary to render the geometry which can quickly become the bottleneck in this particular application.

### coffee

```coffeescript
  voxel_size = 1
  world_size = 64

  voxel_geometry = new Cube( voxel_size, voxel_size, voxel_size )
  world_geometry = new THREE.Geometry

  object = new THREE.Mesh( voxel_geometry, new THREE.MeshBasicMaterial( { color: 0xaaffaa } ) )

  for a in [0...world_size]
    for b in [0...world_size]
      object.position.x = a
      object.position.y = Math.random()
      object.position.z = b
    
      GeometryUtils.merge world_geometry, object

  materials = [new THREE.MeshBasicMaterial({color: 0x666666}), new THREE.MeshBasicMaterial({color: 0x333333, wireframe: true})]
  world_object = new THREE.Mesh world_geometry, materials

  # world_object is now ready to be added to the scene
```

### js

```js
  var a, b, object, voxel_geometry, voxel_size, world_geometry, world_object, world_size;
  voxel_size = 1;
  world_size = 64;
  voxel_geometry = new Cube(voxel_size, voxel_size, voxel_size);
  world_geometry = new THREE.Geometry;

  object = new THREE.Mesh( voxel_geometry, new THREE.MeshBasicMaterial( {
        color: 0xaaffaa
  } ) );

  for (a = 0; (0 <= world_size ? a < world_size : a > world_size); (0 <= world_size ? a += 1 : a -= 1)) {
    for (b = 0; (0 <= world_size ? b < world_size : b > world_size); (0 <= world_size ? b += 1 : b -= 1)) {
      object.position.x = a;
      object.position.y = Math.random();
      object.position.z = b;
      GeometryUtils.merge(world_geometry, object);
    }
  }
  world_object = new THREE.Mesh(world_geometry, [
    new THREE.MeshBasicMaterial({
      color: 0x666666
    }), new THREE.MeshBasicMaterial({
      color: 0x333333,
      wireframe: true
    })
  ]);

  // world_object is now ready to be added to the scene
```

[[http://files.droplr.com/files/11366522/tZcB.Screen%20shot%202010-12-02%20at%204.04.24%20AM.png|frame|alt=chunk]]

Note: for the purposes of this demonstration the voxel's edges have been outlined using a second material. We can increase the framerate dramatically by using only a single material.