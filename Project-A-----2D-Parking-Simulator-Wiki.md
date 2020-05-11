## Project A -- 2D Parking Simulator Wiki

###  Script:

#### CarEntity:
Content is for car, including car motion, color setting, keyboard control...etc. <br/>
**Function :**
![](https://imgur.com/ddOwK47)<br/>    **Url : https://imgur.com/ddOwK47**
* Start(): show up the current gear of the car, and explain how to change the gear.
* FixedUpdate(): decide which gear it is now, setting the speed up and reverse, and also show up the current velocity.
* ChangeColor(Color color): change the color of the car(Sprite).
* ResetColor():change color to white.
* Stop():set the velocity of 0.
* OnCollisionEnter2D(Collision collision):if collision occurs, car will stop and change the color to red.
* OnCollisionStay2D(Collision collision):if collision occurs, car will stop and stay at the place, not move the obstacle.
* OnCollisionExit2D(Collision collision):if the car stop colliding, the color of the car change to white.
* OnTriggerEnter2D(Collider2D other):if the car touches the check point, it will change the color for one second, then change back.
  
#### CheckPoint
Content is for some objects which have some specific task.<br/>
**Function :**
![](https://imgur.com/P102QwG)<br/> **Url :** https://imgur.com/P102QwG
* OnTriggerEnter2D(Collider2D other):if check point is touched, it will destroy itself.
#### ObstacleEntity
Content is for some objects which have some specific task, and will not move after collision.<br/>
**Function :**
![](https://imgur.com/undefined) <br/> **Url :** https://imgur.com/undefined
* Start():set the obstacle component.
* OnCollisionEnter2D(Collision collision):if the obstacle is collided, it changes the color to red.
* OnCollisionExit2D(Collision collision):if the obstacle stop colliding, it changes back color to white.
#### TracingCamera
Content is the setting of the camera. <br/>
**Function :**
![](https://imgur.com/nTdnFES) <br/>    **Url : https://imgur.com/nTdnFES
* LateUpdate():the camera will trace the car, if the car exceed the camera window, but not real time tracing, it will be late a little bit.

**Extra :** <br/>
If the car reverses, the color will change to gray to represent it is reversing.<br/>
Set a streetlamp between the parking space.<br/>
Set a box to prevent the car exceed the place. <br/>