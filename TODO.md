* Replace Catmull-Rom based [SubdivisionModifier](https://github.com/mrdoob/three.js/blob/master/examples/js/modifiers/SubdivisionModifier.js) with a [Loop subdivision implementation](http://en.wikipedia.org/wiki/Loop_subdivision_surface).
* Make [CSS3DRenderer](https://github.com/mrdoob/three.js/blob/master/examples/js/renderers/CSS3DRenderer.js)  `preserve-3d`-less so it works on IE9+.
* `Geometry2` implementation of all [primitives](https://github.com/mrdoob/three.js/tree/master/src/extras/geometries). (Use [PlaneGeometry2](https://github.com/mrdoob/three.js/blob/master/src/extras/geometries/PlaneGeometry2.js) as reference)
* `Geometry2` implementation of all [loaders](https://github.com/mrdoob/three.js/blob/master/examples/js/loaders). (Use [ObjLoader2](https://github.com/mrdoob/three.js/blob/master/examples/js/loaders/OBJLoader2.js) as reference)
* `3DSLoader`
* `MayaLoader` - [resources](http://files.davidoreilly.com/downloads/EXTW_rigs.zip)
* `BVHLoader` - [GWT implementation](https://sites.google.com/a/cgspeed.com/cgspeed/motion-capture/cmu-bvh-conversion), [resources](https://sites.google.com/a/cgspeed.com/cgspeed/motion-capture/cmu-bvh-conversion)
* `MMDLoader` - [blender parser](https://github.com/sugiany/blender_mmd_tools/tree/master/mmd_tools), [spec](http://mikumikudance.wikia.com/wiki/MMD:Polygon_Model_Data)
* WebGLRenderer interface for gl.readPixels. [resource](http://stackoverflow.com/questions/18167797/three-js-retrieve-data-from-webglrendertarget-water-sim)