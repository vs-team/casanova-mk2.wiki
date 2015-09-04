# Intro
In this sample you would find a Space ship which could be controlled using keys to move through out the space.
While moving space will move along with you. 

## Controls 
The controls are listed below:

Forward       :W

Backward      :S

Left          :A

Right         :D

Forward Boost :X

## Code
### World
```C++
worldEntity World = {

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