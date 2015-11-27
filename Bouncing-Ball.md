***
/ ***[Back](https://github.com/vs-team/casanova-mk2/wiki/Casanova-Samples-and-Demos)***
***
# Intro
In this sample you will find a **bouncing ball** which would bounce whenever it collides with an object. The unity scene has been modified, a basketball field have been added to make it a bit more realistic and a controller has been added as well so that when space is pressed it will shoot a bouncing ball forward in the pointing direction, it's also possible to move the camera and pointing angle with the controller. The main **purpose** for this sample is to understand how to deal with **Unity Physics**, in the proxy we have defined the Physics for Unity which will be manipulated with the **logic** made in **Casanova**, have fun!

![Bouncing Ball](http://home.deds.nl/~skypooh/img/BouncingBall.png) 

## Run-able Version
You can play the demo at this [link](http://med.hro.nl/abbam/Bouncing%20Ball/Web.html).

# Downloads
### Source code
The **Bouncing Ball - Full Project** can be downloaded [here](http://med.hro.nl/abbam/Bouncing%20Ball/Full%20Project%20Casanova%20-%20Bouncing%20Ball.rar)
### Proxy
All the **proxy** used in this **project** can be downloaded [here](http://med.hro.nl/abbam/Bouncing%20Ball/Proxy%20Used%20-%20Bouncing%20Ball.rar)

# Controls 
The controls for shooting a bouncing ball, moving the camera and camera pointer are listed below:


**Camera**
* **W**:Forward
* **S**:Backward
* **A**:Left
* **D**:Right
* **E**:Up
* **Q**:Down
* **Mouse**:Pointer

**Shoot a Bouncing Ball**
* **Space**:Shoot

# Code 
In this section you could follow the codes written in **Casanova** with comments assigned to them.


## World 
The **World entity** is the **entry point** of our game. It contains the following:

* A Camera
* A collection of balls
* The control to shoot a bouncing ball

```C++
worldEntity World = {
  //Field names : Type 
  MainCamera : MainCamera // Moving/controllable camera
  Balls : [Ball] // Ball collection

 
  //rule that spawns a ball when space is pressed
  rule Balls =
    //wait space to get pressed
    wait Input.GetKeyDown(KeyCode.Space) 

    //we append a new ball to the current collection of balls
    //we give to the new ball as arguments: current position of the camera and the 
    //forward direction of the camera
    yield new Ball(MainCamera.Position, MainCamera.Forward) :: Balls 
    
  //rule that filters the balls that are destroyed
  rule Balls = 
    yield
     [for b in Balls do // for each ball in the collection "balls"
      where (b.UnityBall.Destroyed = false) // if the ball is not destroyed
      select b] // we select it

  //World Constructor
  Create() =
    {
      Balls = []
      MainCamera = new MainCamera()
    }
  }
```

## MainCamera
The **MainCamera entity** manages the controls for the main camera in unity, the controls are used for:
* Moving the camera position
* Moving the camera pointer
```C++
entity MainCamera =
    {
      inherit UnityCamera // Inherits everything from the UnityCamera
      HorizontalSpeed : float32
      VerticalSpeed : float32
      MaxVelocity : float32 // Max camera movement velocity 

      //rule for moving left with the camera.We keep moving to the left as long as key A is pressed.
      rule Position =
        wait Input.GetKey(KeyCode.A)
        yield Position + Left * dt * MaxVelocity

      //rule for moving right with the camera. We keep moving to the right as long as key D is pressed.
      rule Position =
        wait Input.GetKey(KeyCode.D)
        yield Position + Right * dt * MaxVelocity

      //rule for moving forward with the camera. We keep moving to the forward as long as key W is pressed.
      rule Position =
        wait Input.GetKey(KeyCode.W)
        yield Position + Forward * dt * MaxVelocity 

      //rule for moving backward with the camera. We keep moving to the backword as long as key S is pressed.
      rule Position =
        wait Input.GetKey(KeyCode.S)
        yield Position + Backward * dt * MaxVelocity

      //rule for moving up with the camera. We keep moving to the up as long as key E is pressed.
      rule Position =
        wait Input.GetKey(KeyCode.E)
        yield Position + Up * dt * MaxVelocity

      //rule for moving down with the camera. We keep moving to the down as long as key Q is pressed.
      rule Position =
        wait Input.GetKey(KeyCode.Q)
        yield Position + Down * dt * MaxVelocity

      //Rule of current angle of the player camera
      rule Rotation =
        //We compute the directions towards which the mouse is moving by computing the delta between: the starting position
        //of the mouse, and its current position. This function is provided by unity.
        Quaternion.Euler(0.0f,Input.GetAxis("Mouse X") * HorizontalSpeed, 0.0f) *
        UnityCamera.Rotation * Quaternion.Euler(Input.GetAxis("Mouse Y") * VerticalSpeed, 0.0f, 0.0f)

      //MainCamera Constructor
      Create() = 
        {
          UnityCamera = UnityCamera.Find()//Finds the maincamera in the unity scene
          HorizontalSpeed = 2.0f
          VerticalSpeed = -2.0f
          MaxVelocity = 2.0f
      }
}
```
## Ball
The **Ball entity** will manage the rules that will be applied to the ball that will be added to Unity. More detailed information is added in the comments through out the code below.
```C++
entity Ball = {
  inherit UnityBall // Inherits everything of UnityBall
  
// rule that determines whether the ball is destroyed in UnityBall
// when the ball is destroyed the Destroyed field will be set to true.
  rule Destroyed = 
    //we destroy the ball when its Y coordinate is lower than -10
    wait Position.y < -10.0f
    yield true

  //Ball takes as arguments: position (which defines where the ball will be spawned),
  // and direction (which defines the direction towards which we will apply the impulse to the ball)
  Create(position : Vector3, direction : Vector3) = 
    {
      UnityBall    = UnityBall.Instantiate(direction, position)
    }
}
```
***