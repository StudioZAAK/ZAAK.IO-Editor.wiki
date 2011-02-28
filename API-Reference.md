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

* **Parameters**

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