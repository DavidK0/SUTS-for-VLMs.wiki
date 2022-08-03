Simple object detection does not measure a VLM's spatial understanding. Previous work suggest that VLMs have better object detection skills than other skills, s for a brief comparison I have included some object detection sentences.

## Examples
Here is an example generated images and some associated sentences.

[[https://user-images.githubusercontent.com/9288945/182680859-2540c95c-204f-4019-9aad-a99e70b5971b.png|width=500px]]

|Type|True|False|
|---|---|---|
|basic|A car.|A toaster.|
|style_picture|This picture has a car in it.|This picture has a bus in it.|
|style_render|This 3D render has a car in it.|This 3D render has a jar in it.|

|Type|True|False|
|---|---|---|
|basic|A bicycle.|A jar.|
|style_picture|This picture has a bicycle in it.|This picture has a basket in it.|
|style_render|This 3D render has a bicycle in it.|This 3D render has a jar in it.|