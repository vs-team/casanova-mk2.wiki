***
/ ***[Back](https://github.com/vs-team/casanova-mk2/wiki/Casanova-Samples-and-Demos)***
***
# Intro
In this sample you will find a field of **snowflakes** falling down from the sky around you. With use of **Casanova** we've modified each **snowflake** to have it's own behavior on the field and we've also added a terrain and extra's to the unity scene. It's also possible to move the camera to look around. The main **purpose** of this sample is to show you an example of how to implement **Casanova Physics**, have fun! 

![SnowFlakes](http://home.deds.nl/~skypooh/img/SnowFlake.png)

## Run-able Version
You can play the demo at this [link](http://med.hro.nl/abbam/SnowFlake/Web.html).

# Downloads
### Source code
The **Snow Flake - Full Project** can be downloaded [here](http://med.hro.nl/abbam/SnowFlake/Full%20Project%20Casanova%20-%20Snow%20Flake.rar)
### Proxy
All the **proxy** used in this **project** can be downloaded [here](http://med.hro.nl/abbam/SnowFlake/Proxy%20Used%20-%20Snow%20Flake.rar)

# Controls 
The **control** to look around with the camera is listed below:

**Camera**
* **Mouse**:Pointer

# Code 
In this section you could follow the codes written in **Casanova** with comments assigned to them.

##World  
The **World entity** is the **entry point** of our game. It contains the following:
* A Camera
* A Collection of Snow Flakes
```C++
worldEntity World = {
  MainCamera : MainCamera // Unity Camera
  SnowFlakes : [SnowFlake] // Snowflake list
  MaxSnowFlakes : int //Maximum SnowFlakes

  //this rule  defines if the SnowFlake will be seen or not
  rule SnowFlakes = 
    yield
      [for s in SnowFlakes do //for all SnowFlake in the list 
        where (not s.Destroyed) // where it's not destroyed(not false)
        select s] //select all 

  //this rule defines when more SnowFlakes will be spawned. 
  rule SnowFlakes =
    // wait until the count of SnowFlakes list is lower then the maximum allowed SnowFlakes.
    wait SnowFlakes.Count < MaxSnowFlakes
    let new_snowflakes = // makes a new list of new SnowFlakes
      [for ns in [0..100] do
        select (new SnowFlake(MainCamera.Position))]//makes 50 SnowFlakes and adds them to the new list.
    yield new_snowflakes @ SnowFlakes // Adds the new list of SnowFlake to the Main SnowFlake list.
    wait Random.Range(0.1f, 1.5f) // Wait for random amount of time before spawning more SnowFlakes

  //world constructor
  Create() = 
    //camera will contain the MainCamera from unity
    let camera = new MainCamera()    
    {
      //200 SnowFlakes will be added to the SnowFlake list
      SnowFlakes = 
       [for s in [0..400] do
         select (new SnowFlake(camera.Position))] //Makes 200 SnowFlakes and adds them to List
      MainCamera = camera // MainCamera would be camera( the main camera in unity)
      MaxSnowFlakes = 15000 // Maximum snowflakes is set to 15000
  }
}
```
## MainCamera
The **MainCamera entity** manages the control for the main camera in unity, the control is used for:
* Moving the camera pointer
```C++
entity MainCamera = {
  inherit UnityCamera // inherits everythign of UnityCamera
  HorizontalSpeed : float32
  VerticalSpeed : float32

  rule Rotation =
    //We compute the directions towards which the mouse is moving by computing the delta between: the starting position
    //of the mouse, and its current position. This function is provided by unity.
    Quaternion.Euler(0.0f,Input.GetAxis("Mouse X") * HorizontalSpeed, 0.0f) *
    UnityCamera.Rotation * Quaternion.Euler(Input.GetAxis("Mouse Y") * VerticalSpeed, 0.0f, 0.0f)

  //MainCamera constructor
  Create() = {
    //Finds the camera in Unity
    UnityCamera = UnityCamera.Find()
    HorizontalSpeed = 2.0f
    VerticalSpeed = -2.0f
  }
}

```
## SnowFlake
The **SnowFlake entity** will manage the **rules** that will be applied to the SnowFlake that will be added to Unity, the rules defines the **behaviour** of each **SnowFlake** on the field. The SnowFlake also uses the MainCamera position so that it will always **spawn** more **SnowFlake** around the **MainCamera(Position)**. More detailed information is added in the comment section through out the code below.
```C++
entity SnowFlake = {
  inherit UnitySnowFlake //inherit everything of UnitySnowFlake
  Timer : float32  //will be used to make the SnowFlake float
  RandomX : int
  RandomY : int
  RandomZ : int

  RotationX : float32
  RotationY : float32
  RotationZ : float32

  //this define the timer of the object
  rule Timer = 
    yield Timer + dt // adds deltatime to timer 

  //this rule defines the position of the SnowFlake
  rule Position = 
  // Cosinus(Timer) is used on the X positon here to make the SnowFlake float like a real Snowflake would in reality,
  // the y position drops
  // y position by -0.65 each delta time.
    yield Position + new Vector3(Mathf.Cos(Timer), -0.65f , 0 ) * dt 

  //This defines when the flake will be destroyed 
  rule Destroyed = 
  // wait until the distance between the flake and the camera is greater then 15 if so
    wait Vector3.Distance(Position, world.MainCamera.Position) > 60.0f
    yield true // destroyed is set to true.
  
  //The rules defined below here are used to make the SnowFlake rotate in the correct direction according to the real time.
  //Rule for the horizontal rotation of the SnowFlake 
  rule RotationX = 
   yield RotationX + RandomX * dt
  //Rule for the vertical rotation of the SnowFlake
  rule RotationY = 
   yield RotationY + RandomY * dt
  //Rule for the 3D(Up/Down) rotation of the SnowFlake
  rule RotationZ = 
   yield RotationZ + RandomZ * dt

  rule Rotation = 
   Quaternion.Euler(RotationX,0.0f,0.0f) * Quaternion.Euler(0.0f,RotationY,0.0f) *Quaternion.Euler(0.0f,0.0f,RotationZ)
  
  //For the upcoming rules a waiting range of random number (in this case 1 to 3 seconds)
  //is applied, after the waiting you would see the SnowFlake rotate again in a random direction
  //by a random degree between -30 and 30.Each Rotation axis have it's own random waiting and degree range.
  rule RandomX = 
    wait Random.Range(1,3);
    yield Random.Range(-30,30)

  rule RandomY = 
    wait Random.Range(1,3);
    yield Random.Range(-30,30)

  rule RandomZ = 
    wait Random.Range(1,3);
    yield Random.Range(-30,30)

  //SnowFlake constructor takes the cameraposition as argument.
  Create(camera_position : Vector3) = {  
    // gives timer a random number between -10 and 10
    Timer = Random.Range(-10.0f, 10.0f)   
    //Spawns a snowflake at given positions, we've added random numbers to each position so
    //that not all the flakes will spawn at the same position but different position                                        
    UnitySnowFlake = UnitySnowFlake.Instantiate(new Vector3(camera_position.x + Random.Range(-20.0f, 20.0f),
                                                camera_position.y + 2.0f + Random.Range(0.0f, 3.0f),
                                                camera_position.z + Random.Range(-20.0f, 20.0f)))

    //Variables empty when constructed.
    RandomX = 0
    RandomY = 0
    RandomZ = 0
    //Applying RotationAxis to the field names.
    RotationX = Rotation.x
    RotationY = Rotation.y
    RotationZ = Rotation.z
  }
}
```
***