##generating a single chunk

```coffeescript
  voxel_size = 1
  world_size = 64

  voxel_geometry = new Cube voxel_size, voxel_size, voxel_size
  world_geometry = new THREE.Geometry

  for a in [0...world_size]
    for b in [0...world_size]
      object = new THREE.Mesh voxel_geometry, new THREE.MeshBasicMaterial({color: 0xaaffaa})
      object.position.x = a
      object.position.y = Math.random()
      object.position.z = b
    
      GeometryUtils.merge world_geometry, object

  materials = [new THREE.MeshBasicMaterial({color: 0x666666}), new THREE.MeshBasicMaterial({color: 0x333333, wireframe: true})]
  world_object = new THREE.Mesh world_geometry, materials

  scene.addObject world_object
```

[[http://files.droplr.com/files/11366522/tZcB.Screen%20shot%202010-12-02%20at%204.04.24%20AM.png|frame|alt=chunk]]