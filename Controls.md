# Explanation

Wage has (at the moment) three different control groups that you have to choose from. There is THREE.FlyControls, THREE.PointerLockControls, and there is THREE.ThirdPersonControls. These three different controls can be attached to almost any entity created using Wage. Although, who wants to control a light, or a sound?

# Types of Controls

## FlyControls

### Control Scheme:

***W***: Forward

***A***: Strafe Left

***S***: Backward

***D***: Strafe Right

***Q***: Pitch Left

***R***: Pitch Right

***ALT***: Slow-Down

### Overview

These controls are quite simple, and work well for a spectator mode in a game. To create this type of controls, type this in your main JS file:

    Control.set("fly");

*This can be seen in Noah's example game, Spectator.*

## FPSControls

### Control Scheme

***W***: Forward

***A***: Strafe Left

***S***: Backward

***D***: Strafe Right

***SPACE***: Jump [Note: Only if "canJump" is true]

### Overview

These controls, originially authored by mrdoob, are probably the most widely used controls in Wage. These controls are for fps games, mostly (honestly, can you think of a game that would use pointer locking that isn't first person?). These controls are once again, easily initiated by simply typing this in your main JS file:

    Control.set("fps");

*This can be seen in Marco's example game, Dodgem.*

## ThirdPersonControls

### Control Scheme

***W***: Forward

***A***: Strafe Left

***S***: Backward

***D***: Strafe Right

***SPACE***: Jump [Note: Only if "canJump" is true]

***<CUSTOM>***: Any key you decide to mark.

### Overview

These are the last set of controls that come with Wage as a default controls. While these controls are mainly for Third Person controls, they can be used to create a more free First Person control scheme. These controls are easy to tweak, and easy to add. Just type this into your main JS file:

    Control.set("3rd", <camera>, <object>);

*This can be seen in Noah's example game, Blocky*

# Options

### There are a lot of options that come with these three choices for controls. These are here so that you can tweak them to your heart's desire. All of them can be modified by using:

    Controls.options.fly.<option> = <value>;



## FlyControls Options

The FlyControls setup has a couple of notable options that you might want to keep in mind for your next game!

Here are some of the key options:

  - movementSpeedMultiplier (default: 1) { This is changed to 0.1 when the user hold the alt key }
  - movementSpeed (default: 1) { The movement speed of the object }
  - rollSpeed (default: 0.005) { The roll speed (pitch and yaw) of the object }
  - dragToLook (default: !1) { Whether or not the mouse must be held down to look (using the mouse) }
  - autoForward (default: !1) { Whether or not the player is automatically moving forward }

Most of these are self explanatory, but if you have a question, you can always ask one of our super helpful and hardworking mods!

## FPSControls Options

The FPSControls setup has some pretty good customization, but we still recommend the ThirdPersonControls for a full arrangement of options to be modified to your heart's desire. (The name is misleading, isn't it...)

Here are some of key options:

  - height (default: 1) { The actual height of the player (in the world) }
  - velocity (default: {1, 1, 1}) { The velocity of the player (as a Vec3) }
  - delta (default: 100) { The speed of the movement of the mouse }
  - jumpHeight (default: 1) { The amount of height you jump with }
  - fallFactor (default: 1) { How fast you fall (basically, a replacement for actual gravity) }
  - canJump (default: !1) { Whether or not the player can jump }

## ThirdPersonControls

The ThirdPersonControls are probably the most versatile and interchangeable type of controls there are. It is full of all sorts of options.

Here are some of the key ones:

External Options (Easily accessed):

  - moveSpeed = 0.2;
  - turnSpeed = 0.1;
  - userZoom = true;
  - userZoomSpeed = 1.0;
  - userRotate = true;
  - userRotateSpeed = 1.5;
  - autoRotate = false;
  - autoRotateSpeed = 0.1;
  - YAutoRotation = false;
  - minPolarAngle = 0;
  - maxPolarAngle = Math.PI;
  - minDistance = 0;
  - maxDistance = Infinity;
 
Internal Options (Not so easily accessed):

  - scope = this;
  - EPS = 0.000001;
  - PIXELS_PER_ROUND = 1800;
  - rotateStart = new THREE.Vector2();
  - rotateEnd = new THREE.Vector2();
  - rotateDelta = new THREE.Vector2();
  - zoomStart = new THREE.Vector2();
  - zoomEnd = new THREE.Vector2();
  - zoomDelta = new THREE.Vector2();
  - phiDelta = 0;
  - thetaDelta = 0;
  - scale = 1;  


### This is just about all we have for you on Controls. We hope you learned something!