### THREE.Animation

* **Methods**

  * play
  * pause
  * stop
  * update
  * updateObject
  * getNextKeyWith

### THREE.AnimationHandler

* **Methods**

  * update
  * add
  * remove
  * initData

### THREE.Camera
(extends THREE.Object3D)

* **Methods**

  * updateProjectionMatrix
  * update
  * frustumContains

### THREE.QuakeCamera
(extends THREE.Object3D, THREE.Camera)

### THREE.Color

* **Properties**

  * hex
  * r
  * g
  * b
  * autoUpdate

* **Methods**

  * setRGB
  * setHSV
  * setHex
  * updateHex
  * updateRGB
  * updateStyleString
  * clone

### THREE.Face3

* **Properties**

  * a
  * b
  * c
  * centroid
  * normal
  * vertexNormals
  * materials

### THREE.Face4

* **Properties**

  * a
  * b
  * c
  * d
  * centroid
  * normal
  * vertexNormals
  * materials

### THREE.Geometry

* **Properties**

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

* **Methods**

  * computeCentroids
  * computeFaceNormals
  * computeVertexNormals
  * computeTanges
  * computeBoundingBox
  * computeBoundingSphere
  * sortFacesByMaterial

### THREE.Matrix3

* **Properties**

  * m

* **Methods**

  * transpose
  * transposeIntoArray

### THREE.Matrix4

* **Properties**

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

* **Methods**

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

* **Static**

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

* **Properties**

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

* **Methods**

  * addChild
  * removeChild
  * updateMatrix
  * update

### THREE.Quaternion

* **Properties**

  * x
  * y
  * z
  * w

* **Methods**

  * set
  * setFromEuler
  * calculateW
  * inverse
  * length
  * normalize
  * multiplySelf
  * multiplyVector3

* **Static**

  * slerp

### THREE.Ray

* **Properties**

  * origin
  * direction

* **Methods**

  * intersectScene
  * intersectObject

### THREE.Rectangle

* **Methods**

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

* **Properties**

  * u
  * v

* **Methods**

  * set
  * copy

### THREE.Vector2

* **Properties**

  * x
  * y

* **Methods**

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

* **Properties**

  * x
  * y
  * z

* **Methods**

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

* **Properties**

  * x
  * y
  * z
  * w

* **Methods**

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

* **Properties**

  * position
  * positionWorld
  * positionScreen
  * normal
  * normalWorld
  * normalScreen
  * tangent

### THREE.Light
(extends THREE.Object3D)

* **Properties**

  * color

### THREE.AmbientLight
(extends THREE.Object3D, THREE.Light)

### THREE.DirectionalLight
(extends THREE.Object3D, THREE.Light)

* **Properties**

  * position
  * intensity

### THREE.PointLight
(extends THREE.Object3D, THREE.Light)

* **Properties**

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

* **Properties**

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

* **Properties**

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

* **Properties**

  * id
  * opacity
  * shading
  * blending
  * depth_test
  * wireframe
  * wireframe_linewidth

### THREE.MeshFaceMaterial

### THREE.MeshLambertMaterial

* **Properties**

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

* **Properties**

  * id
  * opacity
  * shading
  * blending
  * depth_test
  * wireframe
  * wireframe_linewidth

### THREE.MeshPhongMaterial

* **Properties**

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

* **Properties**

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

* **Properties**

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

* **Properties**

  * id
  * color
  * opacity
  * blending

### THREE.ParticleDOMMaterial

* **Properties**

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

* **Properties**

  * clone
  * merge

### THREE.RenderTarget

* **Properties**

  * width
  * height
  * wrap_s
  * wrap_t
  * mag_filter
  * min_filter
  * format
  * type

### THREE.Texture

* **Properties**

  * image
  * mapping
  * wrap_s
  * wrap_t
  * mag_filter
  * min_filter
  * needsUpdate

* **Methods**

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

* **Properties**

  * skin
  * skinMatrix
  * hasNoneBoneChildren

* **Methods**

  * update
  * addChild

### THREE.Line
(extends THREE.Object3D)

* **Properties**

  * geometry
  * materials
  * type

### THREE.LineStrip
### THREE.Pieces

### THREE.LOD
(extends THREE.Object3D)

* **Properties**

  * LODs

* **Methods**

  * add
  * update

### THREE.Mesh
(extends THREE.Object3D)

* **Properties**

  * geometry
  * materials
  * filpSided
  * doubleSided
  * overdraw

### THREE.Particle
(extends THREE.Object3D)

* **Properties**

  * materials
  * matrixAutoUpdate

### THREE.ParticleSystem
(extends THREE.Object3D)

* **Properties**

  * geometry
  * materials
  * sortParticles

### THREE.Ribbon
(extends THREE.Object3D)

* **Properties**

  * geometry
  * materials
  * flipSided
  * doubleSided

### THREE.SkinnedMesh
(extends THREE.Object3D, THREE.Mesh)

* **Properties**

  * identityMatrix
  * bones
  * bonesMatrices

* **Methods**

  * update
  * addBone
  * pose

### THREE.Sound
(extends THREE.Object3D)

* **Properties**

  * isLoaded
  * isAddedToDOM
  * isPlaying
  * duration
  * radius
  * volume
  * domElement
  * sources

* **Methods**

  * onLoad
  * addToDOM
  * play
  * pause
  * stop
  * calculateVolumeAndPan
  * update

### THREE.Scene
(extends THREE.Object3D)

* **Properties**

  * objects
  * lights
  * sounds
  * fog
  * matrixAutoUpdate

* **Methods**

  * addChild
  * addChildRecurse
  * removeChild
  * removeChildRecurse
  * addObject
  * removeObject
  * addLight
  * removeLight

### THREE.Fog

* **Properties**

  * color
  * near
  * far

### THREE.FogExp2

* **Properties**

  * color
  * density

### THREE.Projector

* **Methods**

  * projectObjects
  * projectScene
  * unprojectVector

### THREE.CanvasRenderer

* **Properties**

  * domElement
  * autoClear
  * sortObjects
  * sortElements

* **Methods**

  * setSize
  * setClearColor
  * setClearColorHex
  * clear
  * render

### THREE.DOMRenderer

* **Properties**

  * domElement

* **Methods**

  * setSize
  * render

### THREE.SoundRenderer

* **Properties**

  * volume
  * domElement
  * cameraPosition
  * soundPosition

* **Methods**

  * render

### THREE.SVGRenderer

* **Properties**

  * domElement
  * autoClear
  * sortObjects
  * sortElements

* **Methods**

  * setQuality
  * setSize
  * clear
  * render

### THREE.WebGLRenderer

* **Properties**

  * domElement
  * autoClear
  * sortObjects
  * context
  * lights

* **Methods**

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