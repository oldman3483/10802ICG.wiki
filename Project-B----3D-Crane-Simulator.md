## Project B -- 3D Crane Simulator

### Game Picture:
[Game picture 1](https://imgur.com/VqI57xJ)<br>
[Game picture 2](https://imgur.com/N3LL3jv)<br>
### Document:
* Use 'c' to switch the camera between hook camera and free camera.<br>
* Use 'w', 's', 'a', 'd', 'z', and 'x', to make the free camera moves forward, backward, left, right, down, and up.  By clicking the left button of the mouse, the sight moves (the camera won't move) toward to where the mouse is.<br>
* Use 'e' and 'q' control the hook up and down.<br>
* Use 'Up Arrow' and 'Down Arrow' control the trolley ahead and back. <br>
* Use 'Right Arrow' and 'Left Arrow' control the jib rotating in clockwise or counterclockwise.<br>
* Use 'Space' to attach or detatch the object. <br>

* Control the crane to hang up the cube which is on the ground to the top of the building, if the cube turns green means the task successful. <br>

### Objects:
[Object hierarchy](https://imgur.com/g0NVq9k)<br>
* FreeCamera: The camera can move by keyboard and mouse. <br>
* Primitive Generator: Generate some cubes which can be hang up by the hook. <br>
* Map: Including <br>(1) Building: Can be put something on it. <br>(2)Plane: Support all the objects.
* Tower crane: Including 4 part <br>(1) jib:Rotate in 360 degree.<br> (2) trolley:Move toward and backward <br> (3) hook:Hang up object. There is a hook-camera which the sight is displayed below the hook. <br>(4) towermast: base of the crane.<br>
* Camera center: Switch the cameras.



### Script:

#### FlyingHook:[Code](https://github.com/oldman3483/10802ICG/blob/master/projb_crane2/Assets/FlyingHook.cs)
Set up a hook which can hang the cube and move it up and down by pressing 'q' and 'e'. <br> 
**Function :**
* Update():By pressing 'q' and 'e', the hook can move up and down between trolley and cubes. The hook can detect whether there is something below the hook, if yes, in certain distance, the hook will stretch a line to hang it up. <br> 
* UpdateCable(): if the hook joins to something, the cable will be enabled to stretch to hang it up. <br> 
* AttatchOrDetatch(): If the hook doesn't join something and it detects something, press 'Space', the hook will join the object which is detected, and turn it to red. If it detatches the object, it turns back to blue. <br>
* DetectObject():Set a ray from the hook downward to everything below it and if the ray hits something, the object which is hit will turn to yellow, represent that it is detected.<br> 
* RecoverClickedObject():Recover the detected object color. <br>


#### Detect:[Code](https://github.com/oldman3483/10802ICG/blob/master/projb_crane2/Assets/Detect.cs)
Detect whether something is lay on the top of the building, if yes, turn the object to green.<br> 
**Function:**
* ChangeColor(Color color): Change the object to specific color.<br>
* OnCollisionEnter(Collision collision):At the moment, if the object is collided, and in certain position, it turns to green. <br>
* OnCollisionStay(Collision collision):After collision, if it stay at the same place, still change the color to green.<br>
* OnCollisionExit(Collision collision):After collision, if it stops colliding, turn the color back to blue. <br> 

#### CameraCenter:[Code](https://github.com/oldman3483/10802ICG/blob/master/projb_crane2/Assets/CameraCenter.cs)
There are two camera in the scene, one is the free camera which can be controlled by the mouse and keyboard to move the camera, the other one is under the volley toward to the floor. Utilize camera center to switch above two camera by pressing "C" .<br>
**Function :** <br>
* Start(): Initialize the index 0 camera.<br>
* Update(): Check whether switch the camera.<br>
* NextCamera(): Choose next index of camera.<br>
* SelectCamera(int index): Select the specific index of camera.<br>
 
#### FreeCamera:[Code](https://github.com/oldman3483/10802ICG/blob/master/projb_crane2/Assets/FreeCamera.cs)
 The sight will move to where the mouse is, and the camera will move by the keyboard. <br> 
**Function :**
* Start(): Initialize the position of the mouse. <br>
* Update(): By pressing the 'w', 's', 'a', 'd', 'z', and 'x', the free camera moves forward, backward, left, right, down, and up.  By clicking the left button of the mouse, the sight moves (the camera won't move) toward to where the mouse is. <br>
#### Jib:[Code](https://github.com/oldman3483/10802ICG/blob/master/projb_crane2/Assets/Jib.cs)
The action of the jib is including rotation in clockwise or counterclockwise. <br>
**Function :**
* Update(): By pressing the right arrow button and the left arrow button, the jib rotates in clockwise or counterclockwise. <br>  
#### PrimitivesGenerator:[Code](https://github.com/oldman3483/10802ICG/blob/master/projb_crane2/Assets/PrimitivesGenerator.cs)
Generate some cubes which can be hang by the hook. <br>
**Function :**
* Start(): Use the function GeneratePrimives() to generate 20 cubes. <br>
* GeneratePrimives(GameObject primitive, int count): Instantiate the GameObject and put on the random position. <br>
#### Trolley:[Code](https://github.com/oldman3483/10802ICG/blob/master/projb_crane2/Assets/trolley.cs)
The volley moves toward and backward. <br>
**Function :**
* Update(): By pressing the up arrow button and the down arrow button, the volley moves toward and backward. <br>  


### Extra:
* Add the building.<br>
* Set the detection on the top of the building, if the cube is put on it, it will turn to green, means successful.

