# Intro
In this sample we tried implementing the **Asteroid Shooter** in **3D aspect**. The scene have been modified in Unity, with use of Casanova we've modified every behaviour of the gamebojects. We've also implemented a **GUI** to make the game more user friendly. A link to a playable web-version can be found in the next section below, have fun!

![AsteroidShooter3D](http://home.deds.nl/~skypooh/img/AsteroidShooter3D.png)

## Run-able Version
You can play the demo at this link: [Asteroid Shooter 3D](http://med.hro.nl/abbam/Asteroid%20Shooter3D/Web.html)

# Downloads
### Source code
The **Asteroid Shooter 3D - Full Project** can be downloaded [here]()
### Proxy
All the **proxy** used in this **project** can be downloaded [here]()

# Controls 
The controls for **Asteroid Shooter 3D** is listed below:

**Space Shooter**
* **Mouse**:GUI Navigation
* **A**:Moves left
* **D**:Moves right
* **W**:Moves up
* **S**:Moves down
* **Space**:Shoots Beam

# Code 
In this section you could follow the codes written in **Casanova** with comments assigned to them. Note that we've used the **same model** and controls for the **Ship** as the ones in the first tutorial for the **Space Ship**.

##World  
The **World entity** is the **entry point** of our game. It contains the following:  
* A Ship
* A UnityParticleSystem
* A list of Asteroid
* A collection of Beam
* A collection of Beam and Asteroid that are about to collide 
* A collection of Explosion, which will be displayed upon an Asteroid being destroyed by a Beam
* A collection of ShipExplosion, which will be displayed when an Asteroid hits the Ship
* The MainCamera 
* A counter for score
* A counter for the amount of life left
* The rules to manage the gameplay of the Asteroid Shooter 3D 

```C++
worldEntity World = {
  // Fieldname and Type that will be assigned 
  Ship                    : Ship
  UnityParticleSystem     : UnityParticleSystem
  Asteroids               : [Asteroid]
  Beams : [Beam]
  //A list of Beam and Asteroid that's about to collide to each other
  ref CollidingAsteroidsProjectile : [(Beam * Asteroid)] 
  ref CollidingAsteroidsShip : [(Ship * Asteroid)] 
  // A list of Explosion
  ref Explosions          : [Explosion]
  ref ShipExplosions      : [ShipExplosion]
  Camera                  : MainCamera
  ScoreCounter            : UnityScore
  LifeCounter             : UnityLifeBar

  //rule that defines when the game is over.
  rule LifeCounter.GameOver =
    //wait until there's no more life left
    wait LifeCounter.Life <= 0
    wait 1.5f
    //show game over
    yield true

  //rule that defines the score of the player
  rule ScoreCounter.Score =
    //wait until a asteroid have been hit 
    wait CollidingAsteroidsProjectile.Count > 0
    //Adds 10 to score ( 1 asteroid been hit, 1 * 10 = 10 points , add 10 to current score)
    yield ScoreCounter.Score + CollidingAsteroidsProjectile.Count * 10

  //rule that defines the current Life of the player
  rule LifeCounter.Life =
    //wait until a asteroid hits the player
    wait CollidingAsteroidsShip.Count > 0
    //Life is remove 1 life from player
    yield LifeCounter.Life - CollidingAsteroidsShip.Count

  //--------------ShipExplosions Section------------
  //This rule will filters the ShipExplosions that are destroyed
  rule ShipExplosions = 
    yield
      //for each ShipExplosions in the collection of ShipExplosions
      [for e in ShipExplosions do 
        //if the ShipExplosions is not destroyed
        where (not e.Destroyed)   
        //we select it(then it will be visible)
        select e] 

  //This rule will define ShipExplosions
  rule ShipExplosions =
    //list of positions
    let explo = 
      //for each group in CollidingAsteroidsProjectile
      [for x in CollidingAsteroidsShip do
       //make a new ShipExplosions at the position of the group first item.
       select (new ShipExplosion(x.Item1.Position))]
    //If the list contains 1 or more item then,
    if (explo.Count> 0) then
      //add new ShipExplosions to the list of ShipExplosions
      yield explo @ ShipExplosions
    else 
      //else no ShipExplosions was made, list remains the same .
      yield ShipExplosions

  //--------------Explosions Section------------
  //This rule will filters the Explosions that are destroyed
  rule Explosions = 
    yield
      //for each explosion in the collection of explosions
      [for e in Explosions do 
        //if the explosion is not destroyed
        where (not e.Destroyed)   
        //we select it( then it will be visible)
        select e] 

  //This rule will define Explosions
  rule Explosions =
    //list of positions
    let explo = 
      //for each group in CollidingAsteroidsProjectile
      [for x in CollidingAsteroidsProjectile do
       //make a new explosion at the position of the group first item.
       select (new Explosion(x.Item1.Position))]
    //If the list contains 1 or more item then,
    if (explo.Count> 0) then
      //add new explosions to the list of Explosions
      yield explo @ Explosions
    else 
      //else no explosion was made, list remains the same.
      yield Explosions

  //--------------Beams Section------------
  //This rule will instantiate a beam when space is pressed and,
  //Adds it to the BEams list
  rule Beams = 
    //wait until space is pressed
    wait Input.GetKeyDown(KeyCode.Space)
    //Make a new beam and add it to the Beams list
    yield new Beam() :: Beams

  //This rule will filters the beams that are destroyed
  rule Beams = 
    yield //for each beam in beams that's not destroyed, select them
      [for b in Beams do 
        where (not b.Destroyed) 
        select b]    

  //--------------Asteroids Section------------
  //This rule will spawn Asteroid each 0.00005 Seconds.
  rule Asteroids =
    // wait for 0.00005 seconds
    wait 0.0005f
    //Make a new Asteroid at a Random position range,
    //then adds it to the Asteroids list
    yield new Asteroid(new Vector3(Random.Range(-70.0f,70.0f) + Ship.Position.x,
                                   Random.Range(-70.0f,70.0f) + Ship.Position.y, 
                                   Random.Range(70.0f,105.0f) + Ship.Position.z)) :: Asteroids

  //This rule will filters the asteroids that are destroyed
  rule Asteroids = 
    yield//for each Asteroid in Asteroids that's not destroyed, select them
      [for a in Asteroids do 
        where (not a.Destroyed) 
        select a]

  //--------------Colliding Section------------
  //This rule will gather all Asteroid and beam that's about to collide
  rule CollidingAsteroidsProjectile = 
    yield [for b in Beams do //for each beam in Beams
           for a in Asteroids do //for each asteroid in Asteroids
           //where the distance between is less then 1 and not destroyed
           where (Vector3.Distance(a.Position ,b.Position )< 1.0f && not a.Destroyed )
           //Select beam , asteroid.
           select (b,a)]

  //This rule will gather the ship and Asteroid about to collide with the ship
  rule CollidingAsteroidsShip = 
    yield [for a in Asteroids do //for each asteroid in Asteroids
           let ship = Ship
           //where the distance between is less then 1
           where (Vector3.Distance(a.Position, ship.Position) < 1.0f && not a.Destroyed)
           //Select ship , asteroid.
           select (ship, a)]

  //--------------ParticleSystem Section------------
  // The ParticleSystem speed  is based on the VelocityFactor of the frontEngine
  rule UnityParticleSystem.Speed =
    // If the ship isn't moving the particle speed remains 10 
    if Ship.FrontEngine.VelocityFactor.z = 0 then yield 10.0f
    // other wise it will increase according to the ship velocity
    else yield 1000.0f * Ship.FrontEngine.VelocityFactor.z 

 //--------------World Constructor------------
  Create() = 
    let ship = new Ship()
    {
      // Makes ship accesible to be used through Casanova 
      Ship = ship
      Asteroids = []
      Beams = []
      CollidingAsteroidsProjectile = []
      Explosions = []
      CollidingAsteroidsShip = []
      ShipExplosions = []
      Camera = new MainCamera(ship.Position)
      //Search for existing Particlesystem in Unity
      UnityParticleSystem = UnityParticleSystem.Find()
      ScoreCounter = UnityScore.Find()
      LifeCounter = UnityLifeBar.Find()
    }
}  
```

##Asteroid
The **Asteroid entity** manages the rules for the Asteroid. The Asteroid entity contains the following:
* Rule that defines the Position of the Asteroid
* Rule that defines the Rotation of the Asteroid based on a Random number
* Rule that defines when the Asteroid is Destroyed
* Rule that defines the Transparency of the Asteroid

```C++
entity Asteroid = {
  inherit UnityAsteroid

  //Field names : Field types
  RandomX : int
  RandomY : int 
  RandomZ : int
  RotationX : float32
  RotationY : float32
  RotationZ : float32

  //This rule will define the Position of the asteroid
  rule Position = 
    yield Position + new Vector3(0.0f, 0.0f , -15.0f ) * dt 
  
  //For the upcoming rules a waiting range of random number (2 to 4 seconds)
  //is applied, after the waiting you would see the Asteroid rotate again in a random direction,
  //by a random degree between -90 and 90.
  //Each Rotation axis have it's own random waiting and degree range.
  rule RandomX = 
    yield Random.Range(-90,90)
    wait Random.Range(2,4)

    //this rule will define the Speed rotation for Y angle
  rule RandomY = 
    yield Random.Range(-90,90)
    wait Random.Range(2,4)

  //this rule will define the Speed rotation for Z angle
  rule RandomZ = 
    yield Random.Range(-90,90)  
    wait Random.Range(2,4)

  //The rules defined below here are used to make the Asteroid rotate,
  //in the correct direction according to the real time(deltatime).
  //Rule for the horizontal rotation of the Asteroid 
  rule RotationX = 
   yield RotationX + RandomX * dt
  //Rule for the vertical rotation of the Asteroid
  rule RotationY = 
   yield RotationY + RandomY * dt
  //Rule for the 3D(Up/Down) rotation of the Asteroid
  rule RotationZ = 
   yield RotationZ + RandomZ * dt

  rule Rotation = 
   Quaternion.Euler(RotationX,0.0f,0.0f) * Quaternion.Euler(0.0f,RotationY,0.0f) *Quaternion.Euler(0.0f,0.0f,RotationZ)
    
  //This rule defines when the Asteroid will be destroyed,
  rule Destroyed = 
    let b = 
      //for each group in world.CollidingAsteroidsProjectile list, do
      [for ba in world.CollidingAsteroidsShip do
      //where THIS asteroid is the same as the asteroid in that group
       where (this = ba.Item2)
       //Select the asteroid
       select (ba.Item2)]
    //If b contains 1 item or more,
    if (b.Count > 0) then
      //this would mean that the beam is about to hit the asteroid,
      //this asteroid is then set to destroyed.
      yield true

  //This rule defines when the Asteroid will be destroyed,
  rule Destroyed = 
    let b = 
      //for each group in world.CollidingAsteroidsProjectile list, do
      [for ba in world.CollidingAsteroidsProjectile do
      //where THIS asteroid is the same as the asteroid in that group
       where (this = ba.Item2)
       //Select the asteroid
       select (ba.Item2)]
    //If b contains 1 item or more,
    if (b.Count > 0) then
      //this would mean that the beam is about to hit the asteroid,
      //this asteroid is then set to destroyed.
      yield true

  //This rule defines when the Asteroid will be destroyed
  rule Destroyed = 
    //wait until Z-Position is less then 10
    wait Position.z < -20.0f
    //If so destroyed is set to true.
    yield true 
 
  //This rule defines the transparency of the Asteroid
  rule Transparency =
    wait Transparency < 1.0f    //wait transparency lower then 1

    //if Transparency lower then 1,
    //keeps adding 0.025 to the count
    yield Transparency + 0.025f

  //Asteroid constructor which takes a position as argument.
  Create(position : Vector3) = {
    Base = UnityAsteroid.Instantiate(position)
    RandomX = 0
    RandomY = 0
    RandomZ = 0
    RotationX = Rotation.x
    RotationY = Rotation.y 
    RotationZ = Rotation.z 
  }
}
```

## Beam
The **Beam entity** manages the rules for the Beam. The **Beam entity** contains the following:
* Rule that defines the Position/Velocity of the Beam
* Rule that defines when the Beam is Destroyed

```C++
entity Beam = {
  inherit UnityBeam

  //This rule will define the Position of the Beam
  rule Position = 
    yield Position + new Vector3(0.0f, 0.0f , 50.0f ) * dt 

  //This rule defines when the Beam will be destroyed
  rule Destroyed = 
    // wait untill Z-position is miore then 100
    wait Position.z > 100.0f
    //then set Beam to Destroyed(true)
    yield true  
  
  //This rule defines when the Beam will be destroyed,
  rule Destroyed = 
    let b = 
      //for each group in world.CollidingAsteroidsProjectile list, do
      [for ba in world.CollidingAsteroidsProjectile do
      //where THIS Beam is the as as the beam in this group
       where (this = ba.Item1)
       //if so select the beam
       select (ba.Item1)]
    //If b contains 1 or more item
    if (b.Count > 0) then
      //this would mean that the beam hitted a Asteroid,
      //then this beam is set to destroyed(true)
      yield true
  
  //Constructor for Beam, takes no argument
  Create() = {
    Base = UnityBeam.Instantiate() 
  }
}
```

## Explosion  
The **Explosion entity** manages the rules for the Explosion. The **Explosion entity** contains the following:
* Rule that defines when the Explosion is Destroyed
* Takes as argument the position where the Explosion will be spawned.

```C++
entity Explosion = {
  inherit UnityExplosion
    
  //This rule will define when the Explosion will be destroyed
  rule Destroyed =
    let e = 
      //For each explosions in explosions list
      [for ex in world.Explosions do
      //Where THIS is the same as the explosion in the list
       where (this = ex)
       //select explosion
       select (ex)]
    //If e contains 1 or more item
    if (e.Count > 0) then
      //then set explosion to destroyed(true)
      yield true

  //Constructor for Explosion, which takes position as argument for the Explosion
  Create(position : Vector3) = {
    Base = UnityExplosion.Instantiate(position)
  }
}
```

## ShipExplosion 
The **ShipExplosion entity** manages the rules for the ShipExplosion. The **ShipExplosion entity** contains the following:
* Rule that defines when the ShipExplosion is Destroyed
* Takes as argument the position where the ShipExplosion will be spawned.

```C++
entity ShipExplosion = {
  inherit UnityShipExplosion
    
  //This rule will define when the Explosion will be destroyed
  rule Destroyed =
    let e = 
      //For each explosions in explosions list
      [for ex in world.ShipExplosions do
      //Where THIS is the same as the explosion in the list
       where (this = ex)
       //select explosion
       select (ex)]
    //If e contains 1 or more item
    if (e.Count > 0) then
      //then set explosion to destroyed(true)
      yield true
    
  Create(position : Vector3) = {
    Base = UnityShipExplosion.Instantiate(position)
  }
}
```

## MainCamera
The **MainCamera** entity manages the rules for the MainCamera. The **MainCamera entity** contains the following:
* Rule that defines the rotation for the camera
* Rule that defines when the MainCamera will shake and the amount of shakingtime
* Takes as argument the position where the Camera is.

```C++
entity MainCamera = {
  inherit UnityCamera
  DefaultPos  : Vector3
  ShakingTime : float32

  //This rule defines the rotation for the camera
  rule Rotation =
    yield Quaternion.Euler(Vector3.zero)

  //This rule defines the Shaking behaviour for the camera
  rule Position, ShakingTime =

    //as long as ShakingTime equals 0 and the ship collided with a Asteroid,
    .| ShakingTime = 0.0f &&
       (world.CollidingAsteroidsShip.Count > 0 )  => 
    //apply the following: current position,0.5 seconds
      yield Position, 0.5f

    //else as long as ShakingTime equals 0 and a asteroid been destroyed by a beam,
    .| ShakingTime = 0.0f &&
       (world.CollidingAsteroidsProjectile.Count > 0)  => 
    //apply the following: current position,0.2 seconds
      yield Position, 0.2f
    
    //else as long ShakingTime equals 0 or lesser then
    .| ShakingTime <= 0.0f =>
    //apply theship Position + the defaultPositin of the camera, ShakingTime is 0
      yield world.Ship.Position + DefaultPos, 0.0f

    //else as long ShakingTime greater is then 0 seconds then
    .| ShakingTime > 0.0f =>
      //wait delta time
      wait dt
      let x = UnityEngine.Random.Range(-0.5f, 0.5f)
      let y = UnityEngine.Random.Range(-0.5f, 0.5f)
      let z = UnityEngine.Random.Range(-0.5f, 0.5f)    
      //What's happening here is that we apply a random position for the random,
      //Then we place it back where it's supposed to be per frame.
      //This logic will generate a Shaking behaviour.
      //ShakingTime holds the amount of time it will perform this action
      //For each deltatime we substracts it from ShakingTime until it's back to 0
      yield Position + new Vector3(x,y,z), ShakingTime - dt
      wait dt
      yield world.Ship.Position + DefaultPos, ShakingTime - dt
      
 //Constructor for MainCamera: Takes as argument the position of the Ship.
  Create(ship_pos : Vector3) = 
    //def_pos contains the default position for the MainCamera.
    let def_pos = new Vector3(0.0f, 1.0f, -25.0f)
    {
      UnityCamera = UnityCamera.Find(ship_pos + def_pos)
      DefaultPos  = def_pos
      ShakingTime = 0.0f
    }
}
```