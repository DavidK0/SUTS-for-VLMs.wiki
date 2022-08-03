## Overview

An object's absolute frame position is where it lies in an image with respect to the left, right, top, and bottom edges of the picture. An object's absolute frame position is not affected by its orientation or the placement of any other object. To precisely define absolute frame position, I divide  images into 9 continuous sections which each correspond to some English phrase as seen in the following diagram.

[[https://user-images.githubusercontent.com/9288945/182664973-4d7c84bc-7aed-4999-915a-a5323c9e9c5b.png|width=400px]]

There is a 10th non-continuous region (the two white boxes) which are not associated with any English phrase.

To determine where an object lies in an image, I check each of the 8 corners of that object's bounding box and find which regions of the image they lie in. If 5 or more of the 8 corner all lie in the same region, than that object is also said to lie in that region. If no 5 points lie in a single region, that object is not associated with any absolute frame position. Examples of this is in the following diagram.


[[https://user-images.githubusercontent.com/9288945/182664978-9df08306-d53e-4f8b-b59b-c41ba46a6bd6.jpg|width=400px]]

## Example Sentences
Here are some randomly generate images and there associated generated sentences.

