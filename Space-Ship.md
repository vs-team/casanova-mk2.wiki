# Intro
In this sample you would find a Space ship which could be controlled using keys to move through out the space.
While moving through out the universe the environment would also move along with you. 

The controls for the ships and the code are listed in the sections below and have fun!

## Run-able Version
You can play the demo at this [link](http://med.hro.nl/abbam/SpaceShip/tmp.html).

## Controls 
* **W**:Forward  
* **S**:Backward  
* **A**:Left  
* **D**:Right  
* **X**:Forward Boost

## Code 
In this section you could follow the codes written in Casanova with comments assigned to them.


**World**  
Here you have the entry to the world,  
it contains a ship and a starfield(Unity Particle system)
```C++
worldEntity World = 
{
// Fieldname : Type that will be assigned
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


**Ship**  
 Here you have the ship which contains 2 engines:  
1. FrontEngine  
2. SideEngine  
Which will be assigned to the ship along with applied rules.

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

**Engine**  
 Here you have the engine which contains the controllers, option of keys you can press,  
the speed and the Max degree that the ship will point towards when moving.

```C++

```
