## Culling

Faces have an orientation that orientation decides which side is which. And the culling removes the backside in normal circumstances. To see if this is your problem, change the material side to THREE.DoubleSide.

    material.side = THREE.DoubleSide