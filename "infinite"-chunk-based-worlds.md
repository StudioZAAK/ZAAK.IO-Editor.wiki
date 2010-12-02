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

> "No need to generate a new Mesh (neither a new Material) inside the loop. Mesh can be reused. Updated "infinite" chunk based worlds (markdown)"

@mrdoob - thanks for the heads-up. I had a feeling it wasn't optimal. I still have my three.js L plates.

[[http://files.droplr.com/files/11366522/tZcB.Screen%20shot%202010-12-02%20at%204.04.24%20AM.png|frame|alt=chunk]]

Note: for the purposes of this demonstration the voxel's edges have been outlined using a second material. We can increase the framerate dramatically by using only a single material.

# an epic insight

## draw vs fill rates

**draw-rate**: refers to the speed that the actual JavaScript is able to pump drawing instructions out to the GPU.

**fill-rate** refers to how fast the GPU can process a single draw instruction (or rather an entire frame).

If you consume too much CPU you will be limited by your draw-rate. If you consume too much GPU and you will be limited by your fill-rate.

For instance, it's entirely possible to be limited by the GPU when drawing only a single pixel to the screen; if you shader is sufficiently complex. Although, in practise, this will probably never happen with only a single pixel. Instead, this usually happens if you're drawing many overlapping objects on top of one-another; you are essentially wasting time on things that just do not need to be drawn. This is what is happening in our voxel engines at the moment (after merging geometry).

Conversely, if you're attempting to draw many thousands of objects and the shaders are reasonably simple, then you will most likely be limited by the CPU. This was what was happening before we merged the geometry in our voxel engines.

## WebGL vs traditional realtime graphics (DirectX, C++/OpenGL)

WebGL, since it's backed by Javascript, is particularly susceptible to the second type of rate limiting I have mentioned; draw-rate or limiting by the CPU. Even though WebGL forces you to buffer all assets and therefor reduce bandwidth requirements, it's still very easy to be limited by the CPU when drawing with WebGL since execution must jump between the Javascript and "native" components of WebGL extremely frequently -- something which is still very slow to do; even in a fast javascript engine like Chrome's V8.

The solution, as we have proved, is to merge the "static" geometry of the scene into larger but fewer chunks; which like all geometry in WebGL are buffered onto the card when you app initializes. In WebGL it's not so much an issue of bandwidth like it is in most realtime graphics; but rather the slowdown from jumping between JS and native components by performing drawing operations.

The size of the geometry involved becomes unimportant since you are forced to buffer the geometry. "Rendering one large object becomes much faster than a bunch of individual objects" because it's the large amount of draw calls you make to the card which becomes the bottleneck.

You are indeed correct in saying that more vertices/geometry requires more up front processing (to buffer to the card), and it does definitely make an impact in draw-rate or GPU processing; but it's actually rather rare (at least when doing what we're trying to do, when done right) to have this problem in WebGL.

## increasing performance

As for solving the problem that does happen, or trying to increase the fill-rate, you can do one of two things; simplify the shaders or improve you culling. I won't talk about the first since we're already trying using relatively simple shaders but let me give you my opinion/findings about the latter.

## backface culling

> Can there only be culling on complete objects? Not on parts, e.g. faces? I mean, when playing with cubes, one would only ever need to render 3 faces of any cube.

Indeed the "backfaces" can be culled but this is handled for you by most mature 3D APIs including WebGL -- it's called backface culling and is utilised like so

## backface culling in three.js -- three.js/src/renderers/WebGLRenderer.js

    this.setFaceCulling = function ( cullFace, frontFace ) {

    	if ( cullFace ) {

    		if ( !frontFace || frontFace == "ccw" ) {

    			_gl.frontFace( _gl.CCW );

    		} else {

    			_gl.frontFace( _gl.CW );
			
    		}

    		if( cullFace == "back" ) {

    			_gl.cullFace( _gl.BACK );

    		} else if( cullFace == "front" ) {

    			_gl.cullFace( _gl.FRONT );

    		} else {

    			_gl.cullFace( _gl.FRONT_AND_BACK );
			
    		}

    		_gl.enable( _gl.CULL_FACE );

    	} else {

    		_gl.disable( _gl.CULL_FACE );
	
    	}

    };

From what I can gather backface culling is not enabled anywhere in the WebGL renderer by default. In fact it's explicitly disabled in a few examples with 

> webglRenderer.setFaceCulling( 0 );

so unless it's enabled by default in WebGL then it's not being used in any examples. I am probably wrong though as this seems weird to me.

## lies, lies, lies

While I have read (in your links, as well as many times in the past) that Notch performs this backface culling himself in software by using 6 buffers for each "face" of a chunk; it's simply not true. He says himself in this article [TODO find link to sweedish interview]. Since you've buffered all of this geometry anyway, it's rather a waste to use software to perform backface culling (something that's been implemented in hardware for decades).

Like I said though, I've indeed read of it being done; so take it with a grain of salt and try it out for yourself. All of this is very subjective and depends on your circumstances as well as the hardware you're attempting to target.

## what really happens

Alternatively, you should be performing other types of culling; namely occlusion culling. This is where you hide blocks that are not exposed to transparent blocks like air, water and glass. You will need to do this in software, which involves modifying the buffers, but it's very much more than worthwhile as it can save you from rendering what can quickly add up to millions of blocks.

Let's take minecraft's lead and assume we display a flat world comprised of 9x9 chunks, each of size 16x16x128. Without occlusion culling this would be

> 9x9 x 16x16x128 = 1 327 104 blocks

if the world is solid from the "floor" to a height of 64. Double this (2 654 208) if you want to render a solid world. That's alot of blocks; far too many for something like three.js; or any WebGL engine for that matter.

However, with the occlusion culling I propose, you render only the top layer of blocks -- 

> 9x9 x 16x16 = 20 736 blocks

regardless of the height of the world.

## it can be done

Since our world is comprised of only 81 chunks, that's ~100 draw calls for the entire game world when adding players/enemies/environment, which is very much achievable on modest hardware. In fact, we can get a full 60FPS if we do everything else properly.

mrdoob is rather sceptical as to whether this can actually be achieved. Indeed even if you can draw this large amount of blocks, you still need to stream this information to clients. I have a few videos on my youtube channel (http://www.youtube.com/user/pyrotechnick) demoing such a facility; so I have faith that it's possible.

We will see...