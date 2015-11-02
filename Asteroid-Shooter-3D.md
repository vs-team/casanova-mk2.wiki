# Intro
In this sample we tried implementing the Asteroid Shooter in 3D aspect. The scene have been modified in Unity, with use of Casanova 2 we've modified every behaviour of the gamebojects. We've also implemented a GUI to make the game more user friendly. A link to a playable web-version can be found in the next section below, have fun!



## Run-able Version
You can play the demo at this [Asteroid Shooter 3D](http://med.hro.nl/abbam/Asteroid%20Shooter3D/Web.html)

## Controls 
The controls for Asteroid Shooter 3D is listed below:


**Space Shooter**
* **Mouse**:GUI Navigation
* **A**:Moves left
* **D**:Moves right
* **W**:Moves up
* **S**:Moves down
* **Space**:Shoots Beam

## Code 
In this section you could follow the codes written in Casanova with comments assigned to them.

**World**  
The World entity is the entry point of our game. It contains the following:  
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