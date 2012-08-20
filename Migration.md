##r50 → r51dev 

- `CameraHelper` API changes (in progress)
- texture uniform changes (in progress): texture units are now assigned automatically, texture object goes to `value` property instead of `texture` one `{ type: "t", value: 0, texture: map }` => `{ type: "t", value: map }`

##r49 → r50 

- `Vector3`'s `.getRotationFromMatrix( matrix, scale )` to `Vector3`'s `.setEulerFromRotationMatrix( matrix, order )`.
- `Vector3`'s `.getEulerXYZFromQuaternion( quaternion )` and `.getEulerYZXFromQuaternion( quaternion )` to `.setEulerFromQuaternion( quaternion, order )`.
- `DOMRenderer` and `SVGRenderer` no longer included in common build.
- texture coordinates aren't anymore flipped in the geometries, instead textures have `flipY` property (true by default); all models need to be re-exported / reconverted (tools have been updated as well).  
workaround: ```uv.v = 1 - uv.v;```
- `PlaneGeometry` changed back to vertical orientation (facing screen instead of laying on the ground).  
workaround: ```mesh.rotation.x = - Math.PI / 2;``` or ```geometry.applyMatrix( new THREE.Matrix4().makeRotationX( - Math.PI / 2 ) );```
- `doubleSided` / `flipSided` properties moved from `Object3D` to `Material`'s `side` property (`THREE.FrontSide`, `THREE.BackSide` and `THREE.DoubleSide`).
- `objectMatrix` in shaders was renamed to `modelMatrix`.
- JIT caching removed from `Animation`.
- `geometry.dynamic` is now `true` by default.
- `Three.js` build renamed to `three.min.js`.

##r48 → r49

- changed `PlaneGeometry` from vertical to horizontal orientation.
- renamed `__dirtyXXX` attribute properties to `xxxNeedUpdate`.
- removed `Vertex` class, use `Vector3` instead.

##r45 → r46
- `loader.load( { model: url, callback: callback } )` to `loader.load( url, callback )`.