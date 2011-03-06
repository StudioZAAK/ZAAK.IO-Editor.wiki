Albeit the API is getting more and more stable there are some parts that will still change. Animation is still WIP, Materials are likely to change in the near future too.

## <a name="THREE.Animation" href="#THREE.Animation">#</a> THREE.Animation

* __Constructor__

  * `( root, data, interpolationType, JITCompile )`

* __Methods__

  * play `( loop <Boolean>, startTimeMS <Float> )`
  * pause `()`
  * stop `()`
  * update `( deltaTimeMS <Float> )`

## <a name="THREE.AnimationHandler" href="#THREE.AnimationHandler">#</a> THREE.AnimationHandler

* __Methods__

  * update `( deltaTimeMS <Float> )`
  * addToUpdate `( animation )`
  * removeFromUpdate `( animation )`
  * add `( data )`
  * get `( name )`
  * parse `( root )`

## <a name="THREE.Camera" href="#THREE.Camera">#</a> THREE.Camera
(extends <a href="#THREE.Object3D">THREE.Object3D</a>)

* __Properties__

  * fov `<Float>`
  * aspect `<Float>`
  * near `<Float>`
  * far `<Float>`
  * target `<THREE.Vector3>`
  * useTarget `<Boolean>`
  * inverseMatrix `<THREE.Matrix4>`
  * projectionMatrix `<THREE.Matrix4>`

* __Methods__

  * updateProjectionMatrix
  * update

## <a name="THREE.QuakeCamera" href="#THREE.QuakeCamera">#</a> THREE.QuakeCamera
(extends THREE.Object3D, THREE.Camera)

## <a name="THREE.Color" href="#THREE.Color">#</a> THREE.Color

* __Properties__

  * hex
  * r
  * g
  * b
  * autoUpdate

* __Methods__

  * setRGB
  * setHSV
  * setHex
  * updateHex
  * updateRGB
  * updateStyleString
  * clone

## <a name="THREE.Face3" href="#THREE.Face3">#</a> THREE.Face3

* __Properties__

  * a
  * b
  * c
  * centroid
  * normal
  * vertexNormals
  * materials

## <a name="THREE.Face4" href="#THREE.Face4">#</a> THREE.Face4

* __Properties__

  * a
  * b
  * c
  * d
  * centroid
  * normal
  * vertexNormals
  * materials

## <a name="THREE.Geometry" href="#THREE.Geometry">#</a> THREE.Geometry

* __Properties__

  * id
  * vertices
  * faces
  * uvs
  * uvs2
  * colors
  * skinWeights
  * skinIndices
  * boundingBox
  * boundingSphere
  * geometryChunks
  * hasTangents

* __Methods__

  * computeCentroids
  * computeFaceNormals
  * computeVertexNormals
  * computeTanges
  * computeBoundingBox
  * computeBoundingSphere

## <a name="THREE.Matrix3" href="#THREE.Matrix3">#</a> THREE.Matrix3

* __Properties__

  * m

* __Methods__

  * transpose
  * transposeIntoArray

## <a name="THREE.Matrix4" href="#THREE.Matrix4">#</a> THREE.Matrix4

* __Properties__

  * n11
  * n12
  * n13
  * n14
  * n21
  * n22
  * n23
  * n24
  * n31
  * n32
  * n33
  * n34
  * n41
  * n42
  * n43
  * n44
  * flat
  * m33

* __Methods__

  * set
  * identity
  * copy
  * lookAt
  * multiplyVector3
  * multiplyVector3OnlyZ
  * multiplyVector4
  * crossVector
  * multiply
  * multiplyToArray
  * multiplySelf
  * multiplyScalar
  * determinant
  * transpose
  * clone
  * flatten
  * flattenToArray
  * flattenToArrayOffset
  * setTranslation
  * setScale
  * setRotX
  * setRotY
  * setRotZ
  * setRotAxis
  * setPosition
  * setRotationFromEuler
  * setRotationFromQuaternion
  * scale

* __Static__

  * translationMatrix
  * scaleMatrix
  * rotationXMatrix
  * rotationYMatrix
  * rotationZMatrix
  * rotationAxisAngleMatrix
  * makeInvert
  * makeInvert3x3
  * makeFrustum
  * makePerspective
  * makeOrtho

## <a name="THREE.Object3D" href="#THREE.Object3D">#</a> THREE.Object3D

* __Properties__

  * parent `<THREE.Object3D>`
  * children `<THREE.Object3D>`
  * position `<THREE.Vector3>`
  * rotation `<THREE.Vector3>`
  * scale `<THREE.Vector3>`
  * up `<THREE.Vector3>`
  * matrix
  * matrixWorld
  * matrixRotation
  * matrixRotationWorld
  * matrixNeedsUpdate
  * matrixWorldAutoUpdate
  * quaternion
  * useQuaternion
  * boundRadius
  * boundRadiusScale
  * visible `<Boolean>`

* __Methods__

  * addChild
  * removeChild
  * updateMatrix
  * update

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

  * origin
  * direction

* __Methods__

  * intersectScene
  * intersectObject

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

  * set
  * copy
  * add
  * addSelf
  * addScalar
  * sub
  * subSelf
  * cross
  * crossSelf
  * multiply
  * multiplySelf
  * multiplyScalar
  * divideSelf
  * divideScalar
  * negate
  * distanceTo
  * distanceToSquared
  * length
  * lengthSq
  * lengthManhattan
  * normalize
  * setLength
  * isZero
  * clone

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
  * positionWorld
  * positionScreen
  * normal
  * normalWorld
  * normalScreen
  * tangent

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

## <a name="THREE.FlatShadding" href="#THREE.FlatShadding">#</a> THREE.FlatShadding
## <a name="THREE.SmoothShading" href="#THREE.SmoothShading">#</a> THREE.SmoothShading

## <a name="THREE.NormalBlending" href="#THREE.NormalBlending">#</a> THREE.NormalBlending
## <a name="THREE.AdditiveBlending" href="#THREE.AdditiveBlending">#</a> THREE.AdditiveBlending
## <a name="THREE.SubtractiveBlending" href="#THREE.SubtractiveBlending">#</a> THREE.SubtractiveBlending
## <a name="THREE.BillboardBlending" href="#THREE.BillboardBlending">#</a> THREE.BillboardBlending
## <a name="THREE.ReverseSubtractiveBlending" href="#THREE.ReverseSubtractiveBlending">#</a> THREE.ReverseSubtractiveBlending

## <a name="THREE.LineBasicMaterial" href="#THREE.LineBasicMaterial">#</a> THREE.LineBasicMaterial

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

* __Properties__

  * id
  * opacity
  * shading
  * blending
  * depthTest
  * wireframe
  * wireframeLinewidth

## <a name="THREE.MeshPhongMaterial" href="#THREE.MeshPhongMaterial">#</a> THREE.MeshPhongMaterial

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

## <a name="THREE.ParticleCircleMaterial" href="#THREE.ParticleCircleMaterial">#</a> THREE.ParticleCircleMaterial

* __Properties__

  * id
  * color
  * opacity
  * blending

## <a name="THREE.ParticleDOMMaterial" href="#THREE.ParticleDOMMaterial">#</a> THREE.ParticleDOMMaterial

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

## <a name="Uniforms" href="#Uniforms">#</a> Uniforms

* __Properties__

  * clone
  * merge

## <a name="THREE.RenderTarget" href="#THREE.RenderTarget">#</a> THREE.RenderTarget

* __Properties__

  * width
  * height
  * wrapS
  * wrapT
  * magFilter
  * minFilter
  * format
  * type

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
  * flipSided
  * doubleSided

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

## <a name="THREE.Sound" href="#THREE.Sound">#</a> THREE.Sound
(extends THREE.Object3D)

* __Properties__

  * isLoaded
  * isAddedToDOM
  * isPlaying
  * duration
  * radius
  * volume
  * domElement
  * sources

* __Methods__

  * onLoad
  * addToDOM
  * play
  * pause
  * stop
  * calculateVolumeAndPan
  * update

## <a name="THREE.Scene" href="#THREE.Scene">#</a> THREE.Scene
(extends THREE.Object3D)

* __Properties__

  * objects
  * lights
  * sounds
  * fog
  * matrixAutoUpdate

* __Methods__

  * addChild
  * addChildRecurse
  * removeChild
  * removeChildRecurse
  * addObject
  * removeObject
  * addLight
  * removeLight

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

  * projectObjects
  * projectScene
  * unprojectVector

## <a name="THREE.CanvasRenderer" href="#THREE.CanvasRenderer">#</a> THREE.CanvasRenderer

* __Properties__

  * domElement
  * autoClear
  * sortObjects
  * sortElements

* __Methods__

  * setSize
  * setClearColor
  * setClearColorHex
  * clear
  * render

## <a name="THREE.DOMRenderer" href="#THREE.DOMRenderer">#</a> THREE.DOMRenderer

* __Properties__

  * domElement

* __Methods__

  * setSize
  * render

## <a name="THREE.SoundRenderer" href="#THREE.SoundRenderer">#</a> THREE.SoundRenderer

* __Properties__

  * volume
  * domElement
  * cameraPosition
  * soundPosition

* __Methods__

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

* __Properties__

  * domElement
  * autoClear
  * sortObjects
  * context
  * lights

* __Methods__

  * setSize
  * setViewport
  * setScissor
  * setClearColorHex
  * setClearColor
  * clear
  * initMaterial
  * render
  * initWebGLObjects
  * setFaceCulling
  * supportsVertexTextures