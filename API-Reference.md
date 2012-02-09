API documentation focus has moved from this page to the [Sphinx documentation](http://mrdoob.github.com/three.js/docs/48/), as of December 2011. Although this page is still a useful reference, if you would like to contribute to API documentation, please add to the Sphinx documentation.

Bear in mind that the library is still in development and chances are there may be some API changes from revision to revision.

## <a name="THREE.Camera" href="#THREE.Camera">#</a> THREE.Camera
(extends <a href="#THREE.Object3D">THREE.Object3D</a>)

* __Constructor__

  * `()`

* __Properties__

  * matrixWorldInverse `<THREE.Matrix4>`
  * projectionMatrix `<THREE.Matrix4>`
  * projectionMatrixInverse `<THREE.Matrix4>`

* __Methods__

  * lookAt `( target <THREE.Vector3> )`

## <a name="THREE.PerspectiveCamera" href="#THREE.PerspectiveCamera">#</a> THREE.PerspectiveCamera
(extends <a href="#THREE.Object3D">THREE.Object3D</a>, <a href="#THREE.Camera">THREE.Camera</a>)

* __Constructor__

  * `( fov <Number>, aspect <Number>, near <Number>, far <Number> )`

* __Properties__

  * fov `<Number>`
  * aspect `<Number>`
  * near `<Number>`
  * far `<Number>`

* __Methods__

  * updateProjectionMatrix `()`

## <a name="THREE.OrthographicCamera" href="#THREE.OrthographicCamera">#</a> THREE.OrthographicCamera
(extends <a href="#THREE.Object3D">THREE.Object3D</a>, <a href="#THREE.Camera">THREE.Camera</a>)

* __Constructor__

  * `( left <Number>, right <Number>, top <Number>, bottom <Number>, near <Number>, far <Number> )`

* __Properties__

  * left `<Number>`
  * right `<Number>`
  * top `<Number>`
  * bottom `<Number>`
  * near `<Number>`
  * far `<Number>`

* __Methods__

  * updateProjectionMatrix `()`

## <a name="THREE.TrackballCamera" href="#THREE.TrackballCamera">#</a> THREE.TrackballCamera (extends <a href="#THREE.Camera">THREE.Camera</a>)

* __Constructor__

  * `(params)` (documented in extras/cameras/TrackballCamera.js)

* __Methods__

  * update `( parentMatrixWorld <THREE.Matrix4>, forceUpdate <Boolean>, camera <THREE.Camera> )`
  * ...

## <a name="THREE.Color" href="#THREE.Color">#</a> THREE.Color

* __Constructor__

  * `( hex <Number> )`

* __Properties__

  * r `<Number>`
  * g `<Number>`
  * b `<Number>`

* __Methods__

  * copy `( color <THREE.Color> )`
  * setRGB `( r <Number>, g <Number>, b <Number> )`
  * setHSV `( h <Number>, s <Number>, v <Number> )`
  * setHex `( hex <Number> )`
  * getHex `()`
  * getContextStyle `()`
  * clone `()`

## <a name="THREE.Edge" href="#THREE.Edge">#</a> THREE.Edge

* __Constructor__

  * `( v1 <THREE.Vertex>, v2 <THREE.Vertex>, vi1 <Number>, vi2 <Number> )`

* __Properties__

  * vertices `<Array>`
  * vertexIndices `<Array>`
  * faces `<Array>`
  * faceIndices `<Array>`

## <a name="THREE.Face3" href="#THREE.Face3">#</a> THREE.Face3

* __Constructor__

  * `( a <Number>, b <Number>, c <Number>, normal <THREE.Vector3>, color <THREE.Color>, materials <Array> )`

* __Properties__

  * a `<Number>`
  * b `<Number>`
  * c `<Number>`
  * normal `<THREE.Vector3>`
  * vertexNormals `[ <THREE.Vector3>, <THREE.Vector3>, <THREE.Vector3> ]`
  * color `<THREE.Color>`
  * vertexColors `[ <THREE.Color>, <THREE.Color>, <THREE.Color> ]`
  * vertexTangents `<Array>`
  * materials `<Array>`
  * centroid `<THREE.Vector3>`

## <a name="THREE.Face4" href="#THREE.Face4">#</a> THREE.Face4

* __Constructor__

  * `( a <Number>, b <Number>, c <Number>, d <Number>, normal <THREE.Vector3>, color <THREE.Color>, materials <Array> )`

* __Properties__

  * a `<Number>`
  * b `<Number>`
  * c `<Number>`
  * d `<Number>`
  * vertexNormals `[ <THREE.Vector3>, <THREE.Vector3>, <THREE.Vector3>, <THREE.Vector3> ]`
  * normal `<THREE.Vector3>`
  * color `<THREE.Color>`
  * vertexColors `[ <THREE.Color>, <THREE.Color>, <THREE.Color>, <THREE.Color> ]`
  * vertexTangents `<Array>`
  * materials `<Array>`
  * centroid `<THREE.Vector3>`

## <a name="THREE.Geometry" href="#THREE.Geometry">#</a> THREE.Geometry

* __Constructor__

  * `()`

* __Properties__

  * id `<String>`
  * vertices `<Array>`
  * colors `<Array>`
  * faces `<Array>`
  * faceUvs `<Array><Array>`
  * faceVertexUvs `<Array><Array>`
  * morphTargets `<Array><Array>`
  * skinWeights `<Array>`
  * skinIndices `<Array>`
  * boundingBox `<Array>`
  * boundingSphere `<Number>`
  * hasTangents `<Boolean>`

* __Methods__

  * computeCentroids `()`
  * computeFaceNormals `( userVertexNormals <Boolean> )`
  * computeVertexNormals `()`
  * computeTangents `()`
  * computeBoundingBox `()`
  * computeBoundingSphere `()`

## <a name="THREE.Matrix3" href="#THREE.Matrix3">#</a> THREE.Matrix3

* __Constructor__

  * `()`

* __Properties__

  * m `<Array>`

* __Methods__

  * transpose `()`
  * transposeIntoArray `( r <Array> )`

## <a name="THREE.Matrix4" href="#THREE.Matrix4">#</a> THREE.Matrix4

* __Constructor__

  * `( n11 <Number>, n12 <Number>, n13 <Number>, n14 <Number>, n21 <Number>, n22 <Number>, n23 <Number>, n24 <Number>, n31 <Number>, n32 <Number>, n33 <Number>, n34 <Number>, n41 <Number>, n42 <Number>, n43 <Number>, n44 <Number> )`

* __Properties__

  * n11 `<Number>`
  * n12 `<Number>`
  * n13 `<Number>`
  * n14 `<Number>`
  * n21 `<Number>`
  * n22 `<Number>`
  * n23 `<Number>`
  * n24 `<Number>`
  * n31 `<Number>`
  * n32 `<Number>`
  * n33 `<Number>`
  * n34 `<Number>`
  * n41 `<Number>`
  * n42 `<Number>`
  * n43 `<Number>`
  * n44 `<Number>`
  * flat `<Array>`
  * m33 `<THREE.Matrix3>`

* __Methods__

  * set `( n11 <Number>, n12 <Number>, n13 <Number>, n14 <Number>, n21 <Number>, n22 <Number>, n23 <Number>, n24 <Number>, n31 <Number>, n32 <Number>, n33 <Number>, n34 <Number>, n41 <Number>, n42 <Number>, n43 <Number>, n44 <Number> )`
  * identity `()`
  * copy `( m <THREE.Matrix4> )`
  * lookAt `( eye <THREE.Vector3>, center <THREE.Vector3>, up <THREE.Vector3> )`
  * multiplyVector3 `( v <THREE.Vector3> )`
  * multiplyVector4 `( v <THREE.Vector3> )`
  * rotateAxis `( v <THREE.Vector3> )`
  * crossVector `( a <THREE.Vector3> )`
  * multiply `( a <THREE.Matrix4>, b <THREE.Matrix4> )`
  * multiplyToArray `( a <THREE.Matrix4>, b <THREE.Matrix4>, r <Array> )`
  * multiplySelf `( m <THREE.Matrix4> )`
  * multiplyScalar `( s <Number> )`
  * determinant `()`
  * transpose `()`
  * clone `()`
  * flatten `()`
  * flattenToArray `( flat <Array> )`
  * flattenToArrayOffset `( flat <Array>, offset <Number> )`
  * setTranslation `( x <Number>, y <Number>, z <Number> )`
  * setScale `( x <Number>, y <Number>, z <Number> )`
  * setRotationX `( theta <Number> )`
  * setRotationY `( theta <Number> )`
  * setRotationZ `( theta <Number> )`
  * setRotationAxis `( axis <THREE.Vector3>, angle <Number> )`
  * setPosition `( v <THREE.Vector3> )`
  * setRotationFromEuler `( v <THREE.Vector3> )`
  * setRotationFromQuaternion `( v <THREE.Quaternion> )`
  * scale `( v <THREE.Vector3> )`
  * extractPosition `( m <THREE.Matrix4> )`
  * extractRotation `( m <THREE.Matrix4>, s <Number> )`

* __Static__

  * makeInvert `( m1 <THREE.Matrix4>, m2 <THREE.Matrix4> )`
  * makeInvert3x3 `( m1 <THREE.Matrix4> )`
  * makeFrustum `( left <Number>, right <Number>, bottom <Number>, top <Number>, near <Number>, far <Number> )`
  * makePerspective `( fov <Number>, aspect <Number>, near <Number>, far <Number> )`
  * makeOrtho `( left <Number>, right <Number>, bottom <Number>, top <Number>, near <Number>, far <Number> )`

## <a name="THREE.Object3D" href="#THREE.Object3D">#</a> THREE.Object3D

* __Properties__

  * name `<String>` 
  * id `<Number>`
  * parent `<THREE.Object3D>`
  * children `<Array>`
  * up `<THREE.Vector3>`
  * position `<THREE.Vector3>`
  * rotation `<THREE.Vector3>`
  * eulerOrder `<String>`
  * scale `<THREE.Vector3>`
  * dynamic `<Boolean>`
  * doubleSided `<Boolean>`
  * flipSided `<Boolean>`
  * renderDepth `<Number>`
  * rotationAutoUpdate `<Boolean>`
  * matrix `<Matrix4>`
  * matrixWorld `<Matrix4>`
  * matrixRotationWorld `<Matrix4>`
  * matrixAutoUpdate `<Boolean>`
  * matrixWorldNeedsUpdate `<Boolean>`
  * quaternion `<Quaternion>`
  * useQuaternion `<Boolean>`
  * boundRadius `<Number>`
  * boundRadiusScale `<Number>`
  * visible `<Boolean>`
  * castShadow `<Boolean>`
  * receiveShadow `<Boolean>`
  * frustumCulled `<Boolean>`

* __Methods__

  * translate `( distance <Number>, axis <THREE.Vector3> )`
  * translateX `( distance <Number> )`
  * translateY `( distance <Number> )`
  * translateZ `( distance <Number> )`
  * lookAt `( vector <THREE.Vector3> )`
  * add `( object <THREE.Object3D> )`
  * remove `( object <THREE.Object3D> )`
  * getChildByName `( name <String>, doRecurse <Boolean> )`
  * updateMatrix `()`
  * updateMatrixWorld `( force <Boolean> )`

## <a name="THREE.Quaternion" href="#THREE.Quaternion">#</a> THREE.Quaternion

* __Properties__

  * x
  * y
  * z
  * w

* __Methods__

  * set
  * setFromEuler
  * calculateW
  * inverse
  * length
  * normalize
  * multiplySelf
  * multiplyVector3

* __Static__

  * slerp

## <a name="THREE.Ray" href="#THREE.Ray">#</a> THREE.Ray

* __Properties__

  * origin `<THREE.Vector3>`
  * direction `<THREE.Vector3>`

* __Methods__

  * intersectScene `( scene <THREE.Scene> )`
  * intersectObjects `( objects <Array> )`
  * intersectObject `( object <THREE.Object3D> )`

## <a name="THREE.Rectangle" href="#THREE.Rectangle">#</a> THREE.Rectangle

* __Methods__

  * resize
  * getX
  * getY
  * getWidth
  * getHeight
  * getLeft
  * getTop
  * getRight
  * getBottom
  * set
  * addPoint
  * add3Points
  * addRectangle
  * inflate
  * minSelf
  * intersects
  * empty
  * isEmpty

## <a name="THREE.UV" href="#THREE.UV">#</a> THREE.UV

* __Properties__

  * u
  * v

* __Methods__

  * set
  * copy

## <a name="THREE.Vector2" href="#THREE.Vector2">#</a> THREE.Vector2

* __Properties__

  * x
  * y

* __Methods__

  * set
  * copy
  * addSelf
  * add
  * subSelf
  * sub
  * multiplyScalar
  * negate
  * unit
  * length
  * lengthSq
  * clone

## <a name="THREE.Vector3" href="#THREE.Vector3">#</a> THREE.Vector3

* __Properties__

  * x
  * y
  * z

* __Methods__

  * set `( x <Number>, y <Number>, z <Number> )`
  * copy `( source <THREE.Vector3> )`
  * add `( vector1 <THREE.Vector3>, vector2 <THREE.Vector3> )`
  * addSelf `( vector2 <THREE.Vector3> )`
  * addScalar `( factor <Number> )`
  * sub `( vector1 <THREE.Vector3>, vector2 <THREE.Vector3> )`
  * subSelf `( vector2 <THREE.Vector3> )`
  * cross
  * crossSelf
  * multiply `( vector1 <THREE.Vector3>, vector2 <THREE.Vector3> )`
  * multiplySelf `( vector2 <THREE.Vector3> )`
  * multiplyScalar `( factor <Number> )` (only *Self)
  * divideSelf `( vector2 <THREE.Vector3> )`
  * divideScalar `( factor <Number> )` (only *Self)
  * negate
  * distanceTo `( target <THREE.Vector3> )`
  * distanceToSquared
  * length
  * lengthSq
  * lengthManhattan
  * normalize
  * setLength
  * isZero
  * clone `()`

## <a name="THREE.Vector4" href="#THREE.Vector4">#</a> THREE.Vector4

* __Properties__

  * x
  * y
  * z
  * w

* __Methods__

  * set
  * copy
  * add
  * addSelf
  * sub
  * subSelf
  * multiplyScalar
  * divideScalar
  * lerpSelf
  * clone

## <a name="THREE.Vertex" href="#THREE.Vertex">#</a> THREE.Vertex

* __Properties__

  * position

## <a name="THREE.Light" href="#THREE.Light">#</a> THREE.Light
(extends THREE.Object3D)

* __Properties__

  * color

## <a name="THREE.AmbientLight" href="#THREE.AmbientLight">#</a> THREE.AmbientLight
(extends THREE.Object3D, THREE.Light)

## <a name="THREE.DirectionalLight" href="#">#</a> THREE.DirectionalLight
(extends THREE.Object3D, THREE.Light)

* __Properties__

  * position
  * intensity

## <a name="THREE.PointLight" href="#THREE.PointLight">#</a> THREE.PointLight
(extends THREE.Object3D, THREE.Light)

* __Properties__

  * position
  * intensity

## <a name="THREE.Material" href="#THREE.Material">#</a> THREE.Material

## <a name="THREE.FlatShading" href="#THREE.FlatShading">#</a> THREE.FlatShading
## <a name="THREE.SmoothShading" href="#THREE.SmoothShading">#</a> THREE.SmoothShading

## <a name="THREE.NormalBlending" href="#THREE.NormalBlending">#</a> THREE.NormalBlending
## <a name="THREE.AdditiveBlending" href="#THREE.AdditiveBlending">#</a> THREE.AdditiveBlending
## <a name="THREE.SubtractiveBlending" href="#THREE.SubtractiveBlending">#</a> THREE.SubtractiveBlending

## <a name="THREE.LineBasicMaterial" href="#THREE.LineBasicMaterial">#</a> THREE.LineBasicMaterial
(extends THREE.Material)

* __Properties__

  * id
  * color
  * opacity
  * blending
  * depthTest
  * linewidth
  * linecap
  * linejoin
  * vertexColors

## <a name="THREE.MeshBasicMaterial" href="#THREE.MeshBasicMaterial">#</a> THREE.MeshBasicMaterial
(extends THREE.Material)

* __Properties__

  * id
  * color
  * opacity
  * map
  * lightMap
  * envMap
  * combine
  * reflectivity
  * refractionRatio
  * fog
  * shading
  * blending
  * depthTest
  * wireframe
  * wireframeLinewidth
  * wireframeLinecap
  * wireframeLinejoin
  * vertexColors
  * skinning

## <a name="THREE.MeshDepthMaterial" href="#THREE.MeshDepthMaterial">#</a> THREE.MeshDepthMaterial
(extends THREE.Material)

* __Properties__

  * id
  * opacity
  * shading
  * blending
  * depthTest
  * wireframe
  * wireframeLinewidth

## <a name="THREE.MeshFaceMaterial" href="#THREE.MeshFaceMaterial">#</a> THREE.MeshFaceMaterial

## <a name="THREE.MeshLambertMaterial" href="#THREE.MeshLambertMaterial">#</a> THREE.MeshLambertMaterial
(extends THREE.Material)

* __Properties__

  * id
  * color
  * opacity
  * map
  * lightMap
  * envMap
  * combine
  * reflectivity
  * refractionRatio
  * fog
  * shading
  * blending
  * depthTest
  * wireframe
  * wireframeLinewidth
  * wireframeLinecap
  * wireframeLinejoin
  * vertexColors
  * skinning

## <a name="THREE.MeshNormalMaterial" href="#THREE.MeshNormalMaterial">#</a> THREE.MeshNormalMaterial
(extends THREE.Material)

* __Properties__

  * id
  * opacity
  * shading
  * blending
  * depthTest
  * wireframe
  * wireframeLinewidth

## <a name="THREE.MeshPhongMaterial" href="#THREE.MeshPhongMaterial">#</a> THREE.MeshPhongMaterial
(extends THREE.Material)

* __Properties__

  * id
  * color
  * ambient
  * specular
  * shininess
  * opacity
  * map
  * lightMap
  * envMap
  * combine
  * reflectivity
  * refractionRatio
  * fog
  * shading
  * blending
  * depthTest
  * skinning

## <a name="THREE.MeshShaderMaterial" href="#THREE.MeshShaderMaterial">#</a> THREE.MeshShaderMaterial
(extends THREE.Material)

* __Properties__

  * id
  * fragmentShader
  * vertexShader
  * uniforms
  * opacity
  * shading
  * blending
  * depthTest
  * wireframe
  * wireframeLinewidth
  * wireframeLinecap
  * wireframeLinejoin
  * vertexColors
  * skinning

## <a name="THREE.ParticleBasicMaterial" href="#THREE.ParticleBasicMaterial">#</a> THREE.ParticleBasicMaterial
(extends THREE.Material)

* __Properties__

  * id
  * color
  * opacity
  * map
  * size
  * blending
  * depthTest
  * offset
  * vertexColors

## <a name="THREE.ParticleCanvasMaterial" href="#THREE.ParticleCircleMaterial">#</a> THREE.ParticleCanvasMaterial
(extends THREE.Material)

* __Properties__

  * id
  * program
  * opacity
  * blending

## <a name="THREE.ParticleDOMMaterial" href="#THREE.ParticleDOMMaterial">#</a> THREE.ParticleDOMMaterial
(extends THREE.Material)

* __Properties__

  * id
  * domElement

## <a name="THREE.CubeReflectionMapping" href="#THREE.CubeReflectionMapping">#</a> THREE.CubeReflectionMapping
## <a name="THREE.CubeRefractionMapping" href="#THREE.CubeRefractionMapping">#</a> THREE.CubeRefractionMapping
## <a name="THREE.LatitudeReflectionMapping" href="#THREE.LatitudeReflectionMapping">#</a> THREE.LatitudeReflectionMapping
## <a name="THREE.LatitudeRefractionMapping" href="#THREE.LatitudeRefractionMapping">#</a> THREE.LatitudeRefractionMapping
## <a name="THREE.SphericalReflectionMapping" href="#THREE.SphericalReflectionMapping">#</a> THREE.SphericalReflectionMapping
## <a name="THREE.SphericalRefractionMapping" href="#THREE.SphericalRefractionMapping">#</a> THREE.SphericalRefractionMapping
## <a name="THREE.UVMapping" href="#THREE.UVMapping">#</a> THREE.UVMapping

## <a name="THREE.UniformsUtils" href="#THREE.UniformsUtils">#</a> THREE.UniformsUtils

* __Properties__

  * merge
  * clone

## <a name="THREE.Texture" href="#THREE.Texture">#</a> THREE.Texture

* __Properties__

  * image
  * mapping
  * wrapS
  * wrapT
  * magFilter
  * minFilter
  * needsUpdate

* __Methods__

  * clone

## <a name="THREE.MultiplyOperation" href="#THREE.MultiplyOperation">#</a> THREE.MultiplyOperation
## <a name="THREE.MixOperation" href="#THREE.MixOperation">#</a> THREE.MixOperation

## <a name="THREE.RepeatWrapping" href="#THREE.RepeatWrapping">#</a> THREE.RepeatWrapping
## <a name="THREE.ClampToEdgeWrapping" href="#THREE.ClampToEdgeWrapping">#</a> THREE.ClampToEdgeWrapping
## <a name="THREE.MirroredRepeatWrapping" href="#THREE.MirroredRepeatWrapping">#</a> THREE.MirroredRepeatWrapping

## <a name="THREE.NearestFilter" href="#THREE.NearestFilter">#</a> THREE.NearestFilter
## <a name="THREE.NearestMipMapNearestFilter" href="#THREE.NearestMipMapNearestFilter">#</a> THREE.NearestMipMapNearestFilter
## <a name="THREE.NearestMipMapLineaFilter" href="#THREE.NearestMipMapLineaFilter">#</a> THREE.NearestMipMapLineaFilter
## <a name="THREE.LinearFilter" href="#THREE.LinearFilter">#</a> THREE.LinearFilter
## <a name="THREE.LinearMipMapNearestFilter" href="#THREE.LinearMipMapNearestFilter">#</a> THREE.LinearMipMapNearestFilter
## <a name="THREE.LinearMipMapLinearFilter" href="#THREE.LinearMipMapLinearFilter">#</a> THREE.LinearMipMapLinearFilter

## <a name="THREE.ByteType" href="#THREE.ByteType">#</a> THREE.ByteType
## <a name="THREE.UnsignedByteType" href="#THREE.UnsignedByteType">#</a> THREE.UnsignedByteType
## <a name="THREE.ShortType" href="#THREE.ShortType">#</a> THREE.ShortType
## <a name="THREE.UnsignedShortType" href="#THREE.UnsignedShortType">#</a> THREE.UnsignedShortType
## <a name="THREE.FloatType" href="#THREE.FloatType">#</a> THREE.FloatType

## <a name="THREE.AlphaFormat" href="#THREE.AlphaFormat">#</a> THREE.AlphaFormat
## <a name="THREE.RGBFormat" href="#THREE.RGBFormat">#</a> THREE.RGBFormat
## <a name="THREE.RGBAFormat" href="#THREE.RGBAFormat">#</a> THREE.RGBAFormat
## <a name="THREE.LuminanceFormat" href="#THREE.LuminanceFormat">#</a> THREE.LuminanceFormat
## <a name="THREE.LuminanceAlphaFormat" href="#THREE.LuminanceAlphaFormat">#</a> THREE.LuminanceAlphaFormat

## <a name="THREE.Bone" href="#THREE.Bone">#</a> THREE.Bone
(extends THREE.Object3D)

* __Properties__

  * skin
  * skinMatrix
  * hasNoneBoneChildren

* __Methods__

  * update
  * addChild

## <a name="THREE.Line" href="#THREE.Line">#</a> THREE.Line
(extends THREE.Object3D)

* __Properties__

  * geometry
  * materials
  * type

## <a name="THREE.LineStrip" href="#THREE.LineStrip">#</a> THREE.LineStrip
## <a name="THREE.Pieces" href="#THREE.Pieces">#</a> THREE.Pieces

## <a name="THREE.LOD" href="#THREE.LOD">#</a> THREE.LOD
(extends THREE.Object3D)

* __Properties__

  * LODs

* __Methods__

  * add
  * update

## <a name="THREE.Mesh" href="#THREE.Mesh">#</a> THREE.Mesh
(extends THREE.Object3D)

* __Properties__

  * geometry
  * materials
  * filpSided
  * doubleSided
  * overdraw

## <a name="THREE.Particle" href="#THREE.Particle">#</a> THREE.Particle
(extends THREE.Object3D)

* __Properties__

  * materials
  * matrixAutoUpdate

## <a name="THREE.ParticleSystem" href="#THREE.ParticleSystem">#</a> THREE.ParticleSystem
(extends THREE.Object3D)

* __Properties__

  * geometry
  * materials
  * sortParticles

## <a name="THREE.Ribbon" href="#THREE.Ribbon">#</a> THREE.Ribbon
(extends THREE.Object3D)

* __Properties__

  * geometry
  * materials

## <a name="THREE.SkinnedMesh" href="#THREE.SkinnedMesh">#</a> THREE.SkinnedMesh
(extends THREE.Object3D, THREE.Mesh)

* __Properties__

  * identityMatrix
  * bones
  * bonesMatrices

* __Methods__

  * update
  * addBone
  * pose

## <a name="THREE.Scene" href="#THREE.Scene">#</a> THREE.Scene
(extends THREE.Object3D)

* __Properties__

  * objects
  * lights
  * fog
  * matrixAutoUpdate

* __Methods__

  * add (We've also seen addObject() and addChild(). What is the difference? From looking at Scene.js, addObject() is an alias for addChild() ... and add() no longer exists? "addLight()" is also an alias for "addChild()".)
  * remove

## <a name="THREE.Fog" href="#THREE.Fog">#</a> THREE.Fog

* __Properties__

  * color
  * near
  * far

## <a name="THREE.FogExp2" href="#THREE.FogExp2">#</a> THREE.FogExp2

* __Properties__

  * color
  * density

## <a name="THREE.Projector" href="#THREE.Projector">#</a> THREE.Projector

* __Methods__

  * projectObjects ( vector, camera )
  * projectScene ( scene, camera, sort )
  * unprojectVector ( vector, camera )

## <a name="THREE.CanvasRenderer" href="#THREE.CanvasRenderer">#</a> THREE.CanvasRenderer

* __Properties__

  * domElement
  * autoClear
  * sortObjects
  * sortElements

* __Methods__

  * setSize ( width, height )
  * setClearColor ( color, opacity )
  * setClearColorHex ( hex, opacity )
  * clear ()
  * render ( scene, camera )

## <a name="THREE.DOMRenderer" href="#THREE.DOMRenderer">#</a> THREE.DOMRenderer

* __Properties__

  * domElement

* __Methods__

  * setSize
  * render

## <a name="THREE.SVGRenderer" href="#THREE.SVGRenderer">#</a> THREE.SVGRenderer

* __Properties__

  * domElement
  * autoClear
  * sortObjects
  * sortElements

* __Methods__

  * setQuality
  * setSize
  * clear
  * render

## <a name="THREE.WebGLRenderer" href="#THREE.WebGLRenderer">#</a> THREE.WebGLRenderer

* __Constructor__

  * `( parameters <Object> )`

* __Properties__

  * domElement `<HTMLElement>`
  * autoClear `<Boolean>`
  * autoClearColor `<Boolean>`
  * autoClearDepth `<Boolean>`
  * autoClearStencil `<Boolean>`
  * sortObjects `<Boolean>`
  * context `<WebGLContext>`

* __Methods__

  * clear `( color <Boolean>, depth <Boolean>, stencil <Boolean> )`
  * render `( scene <THREE.Scene>, camera <THREE.Camera>, renderTarget <THREE.RenderTarget>, forceClear <Boolean> )`
  * setSize `( width <Number>, height <Number> )`
  * setScissor `( x <Number>, y <Number>, width <Number>, height <Number> )`
  * setViewport `( x <Number>, y <Number>, width <Number>, height <Number> )`
  * setClearColorHex `( hexColor <Number>, opacity <Number> )`
  * setClearColor `( color <THREE.Color>, opacity <Number> )`
  * setFaceCulling `( cullFace [ "front" / "back" ], frontFace [ "cw" / "ccw" ] )`
  * initMaterial `( material <THREE.Material>, lights <Array>, fog <THREE.Fog> )`
  * initWebGLObjects `( scene <THREE.Scene> )`
  * enableScissorTest `( enable <Boolean> )`
  * enableDepthBufferWrite `( enable <Boolean> )`
  * supportsVertexTextures
  * deallocateObject `( object <Object3D> )`
  * deallocateTexture `( texture <Texture> )`

## <a name="THREE.WebGLRenderTarget" href="#THREE.WebGLRenderTarget">#</a> THREE.WebGLRenderTarget

* __Properties__

  * depthBuffer `<Boolean>`
  * format `<Number>`
  * height `<Number>`
  * magFilter `<Number>`
  * minFilter `<Number>`
  * offset: `<THREE.Vector2>`
  * repeat: `<THREE.Vector2>`
  * stencilBuffer `<Boolean>`
  * type `<Number>`
  * width `<Number>`
  * wrapS `<Number>`
  * wrapT `<Number>`

# Extras

## <a name="THREE.Animation" href="#THREE.Animation">#</a> THREE.Animation

* __Constructor__

  * `( root, data, interpolationType, JITCompile )`

* __Methods__

  * play `( loop <Boolean>, startTimeMS <Number> )`
  * pause `()`
  * stop `()`
  * update `( deltaTimeMS <Number> )`

## <a name="THREE.AnimationHandler" href="#THREE.AnimationHandler">#</a> THREE.AnimationHandler

* __Methods__

  * update `( deltaTimeMS <Number> )`
  * addToUpdate `( animation )`
  * removeFromUpdate `( animation )`
  * add `( data )`
  * get `( name )`
  * parse `( root )`

## <a name="THREE.CubeGeometry" href="#THREE.CubeGeometry">#</a> THREE.CubeGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( width <Number>, height <Number>, depth <Number>, segmentsWidth <Number>, segmentsHeight <Number>, segmentsDepth <Number>, materials <Array>, sides <Object> )`

## <a name="THREE.CylinderGeometry" href="#THREE.CylinderGeometry">#</a> THREE.CylinderGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( radiusTop <Number>, radiusBottom <Number>, height <Number>, segmentsRadius <Number>, segmentsHeight <Number>, openEnded <Boolean> )`

## <a name="THREE.ExtrudeGeometry" href="#THREE.ExtrudeGeometry">#</a> THREE.ExtrudeGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( shapes <Array>, options <Object> )`

## <a name="THREE.IcosahedronGeometry" href="#THREE.IcosahedronGeometry">#</a> THREE.IcosahedronGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( subdivisions <Number> )`

## <a name="THREE.LatheGeometry" href="#THREE.LatheGeometry">#</a> THREE.LatheGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( points <Array>, steps <Number>, angle <Number> )`

## <a name="THREE.OctahedronGeometry" href="#THREE.OctahedronGeometry">#</a> THREE.OctahedronGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( radius <Number>, detail <Number> )`

## <a name="THREE.PlaneGeometry" href="#THREE.PlaneGeometry">#</a> THREE.PlaneGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( width <Number>, height <Number>, segmentsWidth <Number>, segmentsHeight <Number> )`

## <a name="THREE.SphereGeometry" href="#THREE.SphereGeometry">#</a> THREE.SphereGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( radius <Number>, segmentsWidth <Number>, segmentsHeight <Number> )`

## <a name="THREE.TextGeometry" href="#THREE.TextGeometry">#</a> THREE.TextGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( text <String>, parameters <Object> )`

## <a name="THREE.TorusGeometry" href="#THREE.TorusGeometry">#</a> THREE.TorusGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( radius <Number>, tube <Number>, segmentsR <Number>, segmentsT <Number, arc <Number> )`

## <a name="THREE.TorusKnotGeometry" href="#THREE.TorusKnotGeometry">#</a> THREE.TorusKnotGeometry
(extends <a href="#THREE.Geometry">THREE.Geometry</a>)

* __Constructor__

  * `( radius <Number>, tube <Number>, segmentsR <Number>, segmentsT <Number, p <Number>, q <Number>, heightScale <Number> )`