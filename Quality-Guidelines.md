## Overview
Your annotations (the boxes that you draw) must follow a strict guideline. The borders of the box must be touching the edge of the object. If it isn't clear whether or not something is a part of the object, do your best to try to get it as accurate as possible. Furthermore, if your box is out of range at first, you are always free to fix it by dragging the borders or the corners of the box to restretch it. You can even move the box around by selecting it (clicking it) and dragging it around with your mouse. Below is an example of sample annotations. 

## Bad Example
![](http://i.imgur.com/TZNnvUv.png)

This annotation contains a large chunk of the road beneath the wheels of the car. You can also see that the right border of the box goes far past the front end of the car.

## Okay Example
![](http://i.imgur.com/hWMfSSf.png)

This annotation is better but not great. The tiny red light near the top of the box actually belongs to the train tracks. While hard to distinguish in this frame, if you look very closely at the car, you can see that its faint outline is actually not a part of the light.

## Good Example
![](http://i.imgur.com/t6QFNN0.png)

The green box touches the car exactly at its edges.

## FAQ
* Should each car be annotated individually?
 * Yes, there should be a box for each car that you see. Do NOT draw one box to cover more than one car.
* How do I deal with overlapping objects?
 * Give an educated guess on how large the object is and where it reaches to.
 * For example, the white pickup truck is covered by the car behind it, but we can give a reasonable estimate of how large it is.
    
  ![](http://i.imgur.com/CELVZWI.png)
* How do I label traffic lights?
 * Label traffic light's inner or outer frame (or something in between that). Do NOT include the pole. If there a multiple traffic lights adjacent to each other, label them as well. The following examples and everything in between them are both acceptable.
  * Ex. ![](http://i.imgur.com/iuK4ouG.jpg)
  * Ex. ![](http://i.imgur.com/ZYrL60h.jpg)
* Does this qualify as a ...?
 * [Refer to guidelines here](Object-Specific-Guidelines)
* How do I deal with cars partially inside a frame of the video?
 * Draw the box of roughly the same size as the object and move it to the object to cover it. We'll add padding to the video in a future update. 
* What do I do when there’s nothing in the frame?
 * Nothing.
* What if I have a highway with a ton of cars?
 * Label all of them. More money for you!
* After I draw my annotations, they disappear. Why?  
 * Boxes have a minimum size and will automatically disappear if they reach that size. Ignore any object too small for now.
