## Object Spawning
Objects are spawned randomly with in 'spawn area', which are the yellow areas in the following image.

[[https://user-images.githubusercontent.com/9288945/182690897-ca4f5b00-1d11-42c6-b1c7-d897228cd2bb.png|width=500px]]

Objects will not spawn if they are outside of the view of the camera, or if they collide with another object. Objects are given a random rotation about the y-axis (randomly turning left and right), and additionally have a chance to be placed sideways or upside down.

## Camera Movement
The camera is placed randomly within a 'camera spot', which the following image shows.

[[https://user-images.githubusercontent.com/9288945/182690909-95b1f969-a1e4-41fd-b573-3934e17a212e.png|width=500px]]

The camera is placed randomly within that box, and points in a random direction defined by the cone starting at the center of the box.

