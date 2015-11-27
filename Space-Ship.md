***
/ ***[Back](https://github.com/vs-team/casanova-mk2/wiki/Casanova-Samples-and-Demos)***
***
# Intro
In this sample you would find a **Space ship** which could be controlled using keys to move through out the space.
While moving through out the universe the environment would also move along with you. The main **purpose** of this sample is to make use of the **basic constructs** in **Casanova**. The controls for the ships and the code are listed in the sections below with comments attached to them explaining how it works, have fun!

![Space Ship](http://home.deds.nl/~skypooh/img/SpaceShip.png)

## Run-able Version
You can play the demo at this [link](http://med.hro.nl/abbam/SpaceShip/tmp.html).
# Downloads

### Source code
The **Space Ship - Full Project** can be downloaded [here](http://med.hro.nl/abbam/SpaceShip/Full%20Project%20Casanova%20-%20Space%20Ship.rar)

### Proxy
All the **proxy** used in this **project** can be downloaded [here](http://med.hro.nl/abbam/SpaceShip/Proxy%20Used%20-%20Space%20Ship.rar)

# Controls 
The controls for **Space Ship** is listed below:

**Space Ship**
* **W**:Forward
* **S**:Backward
* **A**:Left
* **D**:Right
* **X**:Forward Boost

# Code 
In this section you could follow the codes written in **Casanova** with comments assigned to them.
## World
The **World entity** is the **entry point** of our game. It contains the following:
* A Ship
* The star field (UnityParticleSystem)
```C++
worldEntity World = 
{
//General structure example: 
//Fieldname : Type <-| that will be assigned
  Ship : Ship
  UnityParticleSystem : UnityParticleSystem

// The ParticleSystem speed  is based on the VelocityFactor of the frontEngine
  rule UnityParticleSystem.Speed =
// If the ship isn't moving the particle speed remains 10 
    if Ship.FrontEngine.VelocityFactor.z = 0 then yield 10.0f
// other wise it will increase according to the ship velocity
    else yield 1000.0f * Ship.FrontEngine.VelocityFactor.z

// World constructor
  Create() =
    {
      // Makes ship accesible to be used through Casanova 
      Ship = new Ship()
      //Search for existing Particlesystem in Unity
      UnityParticleSystem = UnityParticleSystem.Find()
    }
}
```
## Ship
The **Ship entity** contains 2 **engines** and manages the **rules** for these engines, the engines are as follow:
* FrontEngine
* SideEngine
  
The **rule** that updates **Rotation and Position** of the ship, depends on the **stage** of the **ship engines**.
```C++
entity Ship =
  {

    //Inherits everything of UnityShip
    inherit UnityShip 

    //Fieldname : Type
    FrontEngine : Engine
    SideEngine  : Engine
    
    //Rule for current angle/Rotation of the ship
    rule Rotation =
    //Apply a RotationFactor to each angle of the 3D model 
      yield Quaternion.Euler(FrontEngine.RotationFactor,0.0f,SideEngine.RotationFactor)
    
    //Rule for position of the ship
    rule Position =
      //Current position + Speed your moving foward + how much your moving sideways as well
      yield Position + FrontEngine.VelocityFactor + SideEngine.VelocityFactor

    // Ship Constructor
    Create() =
      {
        //This wil instantiate ship
        UnityShip = UnityShip.Instantiate()
        
        //Atach Engine to field Front engine of ship
        //This will be the ship front engine Which containts  Keys that you can press to go Forward or Back ( and 
        //as well the max amount that it can rotate front or back , and the VelocityFactor (Vector3) according to Keycode
        FrontEngine = new Engine([(KeyCode.X, (90.0f, new Vector3(0.0f, 0.0f, 3.0f)));
                                  (KeyCode.W, (20.0f, new Vector3(0.0f, 0.0f, 1.0f)));
                                  (KeyCode.S, (-20.0f, new Vector3(0.0f, 0.0f, -1.0f)))])  

        //Atach Engine to field Side engine of ship
        //This will be the ship side engine Which containts  Keys that you can press to go Left or Right ( and 
        //as well the max amount that it can Left or right rotate , and the VelocityFactor (Vector3) according to Keycode
        SideEngine  = new Engine([(KeyCode.A, (20.0f, new Vector3(-1.0f, 0.0f, 0.0f)));
                                  (KeyCode.D, (-20.0f, new Vector3(1.0f, 0.0f, 0.0f)))])        
      }
  }
```
## Engine
The **Engine entity** contains the following:
* A Controller that contains the keys pressed, with the Velocity and Rotation factor that follows up when pressed
* An option of keys you can press
* Rule that will define the Velocity
* Rule that will define the Rotation
* Rule that control the state of the engine
```C++
//Entity Engine
entity Engine =
  {
      //Fieldnames : Type 
      RotationFactor : float32
      VelocityFactor : Vector3
      Controllers : [(KeyCode * (float32 * Vector3))] // keycode, max_degree
      KeyPressed : Option<KeyCode * (float32 * Vector3)> // Option Could have some keyspressed  or none
    

      //Rule for when a key is pressed
      rule KeyPressed =
        // Makes a controller which will contain the following
        let controllers =
          //Returns a collection of keys pressed
          [for c in Controllers do
           where Input.GetKey(c.Item1)
           select c]
        // If the collection contains more then 0 items then
        if controllers.Count > 0 then 
          //Some keys are pressed ( First read will be priority)
          yield Some controllers.Head
        else 
          //else no keys are pressed put None
          yield None

      //Rule for Velocity
      rule VelocityFactor =
        //wait untill a key is pressed
        wait KeyPressed.IsSome
        //Keys being held down, place keyvalue in key_pressed
        let key_pressed = KeyPressed.Value
        //Since keys are being pressed  Velocity = VelocityFactor(Vector3) of key pressed * Dt
        yield key_pressed.Item2.Item2 * dt
        //wait until the key is not pressed anymore
        wait not Input.GetKey(key_pressed.Item1)
        // Velocity is set to zero
        yield Vector3.zero

      // Rule for rotation factor
      rule RotationFactor =
        //wait untill a key is pressed
        wait KeyPressed.IsSome
        //We assign the keypressed to key_pressed
        let key_pressed = KeyPressed.Value
        //If the keypressed MaxDegree is higher then 0(the ship is rotating forward) then
        if key_pressed.Item2.Item1 > 0 then
          //As long as the desired degree is not reached and the key is still being pressed 
          while(RotationFactor < key_pressed.Item2.Item1 && Input.GetKey(key_pressed.Item1)) do
            // For every frame it increases the rotation angle
            yield RotationFactor + dt * 20.0f
        //else the ship is rotating backwards
        else
          //As long as the desired degree is not reached and the key is not being pressed 
          while(RotationFactor > key_pressed.Item2.Item1 && Input.GetKey(key_pressed.Item1)) do
            // For every frame it decreases the rotation angle
            yield RotationFactor - dt * 20.0f

        //( wait untill a key is being pressed) is false - in other words no keys are being pressed 
        wait not Input.GetKey(key_pressed.Item1)   
        //If the angle is higher then 0 ( is pointing forward on that angle of the 3d model)  then
        if RotationFactor > 0 then
          //As long as the desired degree is not reached and there is no key being pressed 
          while(RotationFactor > 0 && not Input.GetKey(key_pressed.Item1)) do
            // For every frame it decreases the rotation angle
            yield RotationFactor - dt * 20.0f
        //else the angle is lower then 0 ( is pointing backward on that angle of the 3d model)
        else
           //As long as the desired degree is not reached and there is no key being pressed 
          while(RotationFactor < 0 && not Input.GetKey(key_pressed.Item1)) do
            //For every frame it increases the rotation angle
            yield RotationFactor + dt * 20.0f
      
      //Engine constructor that takes argument ( controllers : type Keycode,(maxdegree,velocityfactor)
      Create(controllers : [(KeyCode * (float32 * Vector3))]) = {
        
        RotationFactor = 0.0f
        //Assign controllers to option field Controllers
        Controllers = controllers
        VelocityFactor = Vector3.zero
        KeyPressed = None
      }

  }
```
***