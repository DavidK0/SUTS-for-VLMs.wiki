## Welcome to the 'SUTS for CVLMs' wiki
SUTS for CVLMS is a spatial understanding (SU) test suite (TS) for contrastive vision-language models (CVLMs). There are currently 4 main test types in the test suite, and each one works by generating an image along with a pairs of sentence captions in which one sentence describes the image and the other falsely describes the image. The job of the CVLM is to identify the correct sentence captions.

Image generation is done using Unity. See more at [Object Spawning and Camera Movement](https://github.com/DavidK0/SUTS-for-CVLMs/wiki/Object-Spawning-and-Camera-Movement)
 
The main test types so far are described at the following pages. 
* [Absolute Frame Position](https://github.com/DavidK0/SUTS-for-CVLMs/wiki/Absolute-Frame-Position)
* [Relative frame Position](https://github.com/DavidK0/SUTS-for-CVLMs/wiki/Relative-Frame-Position)
* [Relative Scene Position](https://github.com/DavidK0/SUTS-for-CVLMs/wiki/Relative-Scene-Position)
* [Orientation](https://github.com/DavidK0/SUTS-for-CVLMs/wiki/Orientation)

Additionally there is one test unrelated to spatial understanding.
* [Simple Object Detection](https://github.com/DavidK0/SUTS-for-CVLMs/wiki/Simple-Object-Detection)

## Possible continuations
There are three more test types that I could implement.
* Absolute Scene Position (not implemented)
* Size (not implemented)
* Relational Object Detection (not implemented)

Other improvements would be to add:
* More objects
* More scenes (indoors, in a forest, etc.)
* More relation types (eg. 'near' and 'between')
* Object counting (eg. "Two dogs are to the left").