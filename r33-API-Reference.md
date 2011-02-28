### THREE.Animation

* __Methods__

  * play `( loop <Boolean> )`
  * pause `()`
  * stop `()`
  * update `( time <Float> )`
  * updateObject `( h, currentTime, unloopedCurrentTime )`
  * getNextKeyWith `( type, h, key )`

### THREE.AnimationHandler

* __Methods__

  * update
  * add
  * remove
  * initData

### THREE.Camera
(extends THREE.Object3D)

* __Properties__

  * fov `<Float>`
  * aspect `<Float>`
  * near `<Float>`
  * far `<Float>`
  * screenCenterX `<Float>`
  * screenCenterY `<Float>`
  * target `<THREE.Vector3>`
  * useTarget `<Boolean>`
  * up `<THREE.Vector3>`
  * inverseMatrix `<THREE.Matrix4>`
  * projectionMatrix `<THREE.Matrix4>`

* __Methods__

  * translateX
  * translateY
  * translateZ
  * updateProjectionMatrix
  * update
  * frustumContains

### THREE.QuakeCamera
(extends THREE.Object3D, THREE.Camera)

### THREE.Color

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

### THREE.Face3

* __Properties__

  * a
  * b
  * c
  * centroid
  * normal
  * vertexNormals
  * materials

### THREE.Face4

* __Properties__

  * a
  * b
  * c
  * d
  * centroid
  * normal
  * vertexNormals
  * materials

### THREE.Geometry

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
  * sortFacesByMaterial

### THREE.Matrix3

* __Properties__

  * m

* __Methods__

  * transpose
  * transposeIntoArray

### THREE.Matrix4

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

### THREE.Object3D

* __Properties__

  * id
  * parent
  * children
  * position
  * positionScreen
  * rotation
  * scale
  * matrix
  * matrixWorld
  * matrixRotation
  * matrixRotationWorld
  * matrixNeedsUpdate
  * matrixAutoUpdate
  * quaternion
  * useQuaternion
  * boundRadius
  * boundRadiusScale
  * visible

* __Methods__

  * addChild
  * removeChild
  * updateMatrix
  * update

### THREE.Quaternion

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

### THREE.Ray

* __Properties__

  * origin
  * direction

* __Methods__

  * intersectScene
  * intersectObject

### THREE.Rectangle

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

### THREE.UV

* __Properties__

  * u
  * v

* __Methods__

  * set
  * copy

### THREE.Vector2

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

### THREE.Vector3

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

### THREE.Vector4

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

### THREE.Vertex

* __Properties__

  * position
  * positionWorld
  * positionScreen
  * normal
  * normalWorld
  * normalScreen
  * tangent

### THREE.Light
(extends THREE.Object3D)

* __Properties__

  * color

### THREE.AmbientLight
(extends THREE.Object3D, THREE.Light)

### THREE.DirectionalLight
(extends THREE.Object3D, THREE.Light)

* __Properties__

  * position
  * intensity

### THREE.PointLight
(extends THREE.Object3D, THREE.Light)

* __Properties__

  * position
  * intensity

### THREE.Material

### THREE.FlatShadding
### THREE.SmoothShading

### THREE.NormalBlending
### THREE.AdditiveBlending
### THREE.SubtractiveBlending
### THREE.BillboardBlending
### THREE.ReverseSubtractiveBlending

### THREE.LineBasicMaterial

* __Properties__

  * id
  * color
  * opacity
  * blending
  * depth_test
  * linewidth
  * linecap
  * linejoin
  * vertex_colors

### THREE.MeshBasicMaterial

* __Properties__

  * id
  * color
  * opacity
  * map
  * light_map
  * env_map
  * combine
  * reflectivity
  * refraction_ration
  * fog
  * shading
  * blending
  * depth_test
  * wireframe
  * wireframe_linewidth
  * wireframe_linecap
  * wireframe_linejoin
  * vertex_colors
  * skinning

### THREE.MeshDepthMaterial

* __Properties__

  * id
  * opacity
  * shading
  * blending
  * depth_test
  * wireframe
  * wireframe_linewidth

### THREE.MeshFaceMaterial

### THREE.MeshLambertMaterial

* __Properties__

  * id
  * color
  * opacity
  * map
  * light_map
  * env_map
  * combine
  * reflectivity
  * refraction_ration
  * fog
  * shading
  * blending
  * depth_test
  * wireframe
  * wireframe_linewidth
  * wireframe_linecap
  * wireframe_linejoin
  * vertex_colors
  * skinning

### THREE.MeshNormalMaterial

* __Properties__

  * id
  * opacity
  * shading
  * blending
  * depth_test
  * wireframe
  * wireframe_linewidth

### THREE.MeshPhongMaterial

* __Properties__

  * id
  * color
  * ambient
  * specular
  * shininess
  * opacity
  * map
  * light_map
  * env_map
  * combine
  * reflectivity
  * refraction_ratio
  * fog
  * shading
  * blending
  * depth_test
  * skinning

### THREE.MeshShaderMaterial

* __Properties__

  * id
  * fragment_shader
  * vertex_shader
  * uniforms
  * opacity
  * shading
  * blending
  * depth_test
  * wireframe
  * wireframe_linewidth
  * wireframe_linecap
  * wireframe_linejoin
  * vertex_colors
  * skinning

### THREE.ParticleBasicMaterial

* __Properties__

  * id
  * color
  * opacity
  * map
  * size
  * blending
  * depth_test
  * offset
  * vertex_colors

### THREE.ParticleCircleMaterial

* __Properties__

  * id
  * color
  * opacity
  * blending

### THREE.ParticleDOMMaterial

* __Properties__

  * id
  * domElement

### THREE.CubeReflectionMapping
### THREE.CubeRefractionMapping
### THREE.LatitudeReflectionMapping
### THREE.LatitudeRefractionMapping
### THREE.SphericalReflectionMapping
### THREE.SphericalRefractionMapping
### THREE.UVMapping

### Uniforms

* __Properties__

  * clone
  * merge

### THREE.RenderTarget

* __Properties__

  * width
  * height
  * wrap_s
  * wrap_t
  * mag_filter
  * min_filter
  * format
  * type

### THREE.Texture

* __Properties__

  * image
  * mapping
  * wrap_s
  * wrap_t
  * mag_filter
  * min_filter
  * needsUpdate

* __Methods__

  * clone

### THREE.MultiplyOperation
### THREE.MixOperation

### THREE.RepeatWrapping
### THREE.ClampToEdgeWrapping
### THREE.MirroredRepeatWrapping

### THREE.NearestFilter
### THREE.NearestMipMapNearestFilter
### THREE.NearestMipMapLineaFilter
### THREE.LinearFilter
### THREE.LinearMipMapNearestFilter
### THREE.LinearMipMapLinearFilter

### THREE.ByteType
### THREE.UnsignedByteType
### THREE.ShortType
### THREE.UnsignedShortType
### THREE.FloatType

### THREE.AlphaFormat
### THREE.RGBFormat
### THREE.RGBAFormat
### THREE.LuminanceFormat
### THREE.LuminanceAlphaFormat

### THREE.Bone
(extends THREE.Object3D)

* __Properties__

  * skin
  * skinMatrix
  * hasNoneBoneChildren

* __Methods__

  * update
  * addChild

### THREE.Line
(extends THREE.Object3D)

* __Properties__

  * geometry
  * materials
  * type

### THREE.LineStrip
### THREE.Pieces

### THREE.LOD
(extends THREE.Object3D)

* __Properties__

  * LODs

* __Methods__

  * add
  * update

### THREE.Mesh
(extends THREE.Object3D)

* __Properties__

  * geometry
  * materials
  * filpSided
  * doubleSided
  * overdraw

### THREE.Particle
(extends THREE.Object3D)

* __Properties__

  * materials
  * matrixAutoUpdate

### THREE.ParticleSystem
(extends THREE.Object3D)

* __Properties__

  * geometry
  * materials
  * sortParticles

### THREE.Ribbon
(extends THREE.Object3D)

* __Properties__

  * geometry
  * materials
  * flipSided
  * doubleSided

### THREE.SkinnedMesh
(extends THREE.Object3D, THREE.Mesh)

* __Properties__

  * identityMatrix
  * bones
  * bonesMatrices

* __Methods__

  * update
  * addBone
  * pose

### THREE.Sound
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

### THREE.Scene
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

### THREE.Fog

* __Properties__

  * color
  * near
  * far

### THREE.FogExp2

* __Properties__

  * color
  * density

### THREE.Projector

* __Methods__

  * projectObjects
  * projectScene
  * unprojectVector

### THREE.CanvasRenderer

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

### THREE.DOMRenderer

* __Properties__

  * domElement

* __Methods__

  * setSize
  * render

### THREE.SoundRenderer

* __Properties__

  * volume
  * domElement
  * cameraPosition
  * soundPosition

* __Methods__

  * render

### THREE.SVGRenderer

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

### THREE.WebGLRenderer

* __Properties__

  * domElement
  * autoClear
  * sortObjects
  * context
  * lights

* __Methods__

  * setSize
  * setClearColorHex
  * setClearColor
  * clear
  * initMaterial
  * render
  * initWebGLObjects
  * removeObject
  * setFaceCulling
  * supportsVertexTextures