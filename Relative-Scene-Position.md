The scene position of an object relative to another object describes the relation between the two objects with respect to the local orientation of one of the objects. Relative scene position is affected by the orientation of only one of the objects.

## Detection
Relative scene positions are defined by 4 'cones' of space around a given object. The cones rotated to align with the object. The following images shows the 4 cones around a cat.

[[https://user-images.githubusercontent.com/9288945/182688912-110638c1-16e8-4cd3-bd78-2e09a9d12278.png|width=500px]]


## Examples
Here is an example generated image and some associated sentences.

[[https://user-images.githubusercontent.com/9288945/182676007-dd5e1ea1-9f34-47c6-af3e-cb5ef995b7df.png|width=500px]]

|True|False|
|---|---|
|A bus is to the cat's right.|A bus is to the cat's left.|
|The cat is to a bus's left.|A bus is facing away from the cat.|
|The cat is facing away from a bus.|The cat is facing a bus.|
|A bus is to a bus's left.|A bus is to a bus's right.|
|A bus is facing away from a bus.|A bus is to a bus's right.|
|The cat is to a bus's right.|A bus is facing away from the cat.|