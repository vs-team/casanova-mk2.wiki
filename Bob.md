# Intro
In this sample we will be using the function called RayCast from Unity, we will be using Bob as test subject.
On mouse hover Bob would be highlighted, if you click on Bob, Bob would be selected and would start walking straight. An icon would appear above showing Bob is active/selected(with the help of spotlight we indicate that "this" Bob is active), if you click away or select another one of the other Bob then "this" Bob would stop moving. We've modified the scene and terain. The result can be seen in the image below, there's also a run-able version in the section below, have fun!

![Bobs](http://home.deds.nl/~skypooh/img/Bob.png)

## Run-able Version
You can play the demo at this [link](http://med.hro.nl/abbam/Bob/Web.html).

## Controls 
The control for Bob and for moving the camera around is listed below:


**MainCamera - Keyboard**
* **W**: Look Up
* **S**: Look Down
* **A**: Look Left  
* **D**: Look Right  
* **LeftShift**: Move Forward
* **Space**: Move Backward

**Bob - Mouse**
* **LeftClick**: Able to select Bob.

## Code 
In this section you could follow the codes written in Casanova with comments assigned to them.


**World**  
The World entity is the entry point of our game. It contains a collection of Bobs which will be spawned at the beginning of the game and the main camera for Unity.
```C++
worldEntity World = { 
  bobbies : [Bob]   //Array list of Bob
  MainCamera : MainCamera //Main Camera Unity
  
  Create() =
    {
      bobbies = [Bob.Create("1") ;Bob.Create("2") ; Bob.Create("3")] // Creates 3 Bobs in the list bobbies
      MainCamera = new MainCamera() //The Main Camera in Unity
    }
}
```
**UnityBob**  
In UnityBob there are the properties:IsHit, MouseHover and Selected, which are used in the entity Bob and the code is as follow(note that the following code is written in C#):
```C++
//---- RayCasting at Mouse Location clicked.
 public bool IsHit
{
  get
  {
    //Creates a Raycast and set it to the mouses cursor position in game.
    Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
    
    RaycastHit hit;

    //checks if the raycast hits something
    //(hit is the gameobject that the raycast collided with)
    if (Physics.Raycast(ray, out hit))
      //if the hit object is the same as this bob, return true
      if (this.gameObject.Equals(hit.collider.gameObject))
        return true;
      //otherwise it's not this bob return false
      else
        return false;
    //if no Bob was hit at all, return false.
    else
      return false;
  }
}
//-------Code for MouseHover
  public bool MouseHover
  {
    get
    { return mouseHover; }
    set
    {
      if (!selected)//if not selected value is false
      {
        mouseHover = value;
        spotlight.enabled = value;
      }
    }
  }
//-------Code for Selected
  public bool Selected
  {

    get
    {
      return selected;
    }
    set
    {
      selected = value;
      sphere.enabled = value;//Enable icon
      spotlight.enabled = value;//Lights on
    }
  }
```
**Bob**  
The Bob entity contains the rules to manage Bob. The rules which can be found in this entity will decide when a certain Bob is selected or not and as well which Bob would be highlighted on mouse hover or when selected. When a certain Bob is selected then, an icon would appear above it.
```C++
entity Bob = {
  inherit UnityBob // inherits everything of UnityBob

  //This rule will define the current Velocity of bob,
  //and the currentAnimation of bob
  rule Velocity, CurrentAnimation =
    //As long as bob is NOT selected, Bob is Idle and not moving
    .| not Selected =>  // As long .|
      yield Vector3.zero, BobAnimation.Idle
    //Else bob is selected and bob is Walking,
    //Bob Velocity is forward times delta time.
    //Foward will move bob in the direction bo'b is facing.
    .| _ =>   //otherwise .| _ 
      yield Velocity + Forward * dt, BobAnimation.Walk 
   
  //This rule defines If the spotlight will be on or off on MouseHover
  rule MouseHover =
    //IsHit is True then yield Light on Else is False Light is off.
    yield IsHit
 
  //This rule defines if bob is Selected or not.
  rule Selected =
    //Wait until Left Mouse button is pressed.
    wait Input.GetMouseButtonDown(0)
    //If mouse button was pressed, Selected is IsHit.
    //IsHit will return true if the raycast touches this Bob.
    //else it will return false and this bob remains unselected.
    yield IsHit
  
  //this rule Position will define the position of bob
  rule Position = 
    //Bobs position is the current velocity that bob is moving with times delta time.
    Position + Velocity * dt

  //This is the constructor to create bob which takes a string as argument
  Create(name : string) =
   {
      Base = UnityBob.Find(name)
   }
}
```
**MainCamera**  
The MainCamera entity contains the rules to manage the Main Camera in Unity. The rules found in this entity defines the controls for the Main Camera movement and rotation in Unity.
```C++
entity MainCamera = { 
  inherit UnityCamera 
  MinusSpeed : float32
  PlusSpeed : float32
  MaxVelocity : float32 

  //rule for moving forward with the camera. 
  //We keep moving to the forward as long as the key LeftShift is being pressed.
  rule Position =
    wait Input.GetKey(KeyCode.LeftShift)
    yield Position + Forward * dt * MaxVelocity 

  //rule for moving backward with the camera. 
  //We keep moving to the backwards as long as the key Space is being pressed.
  rule Position =
    wait Input.GetKey(KeyCode.Space)
    yield Position + Backward * dt * MaxVelocity

//-------- Rotate Left and right
  //This rule will rotate the camera to look Left
  rule Rotation =
    //Waits until the key A is being pressed
    wait Input.GetKey(KeyCode.A)
    //We compute the direction of the camera angle, by an amount of speed. 
    //This function is provided by unity.
    yield Quaternion.Euler(0.0f, MinusSpeed , 0.0f) *
    UnityCamera.Rotation * Quaternion.Euler(0.0f, 0.0f, 0.0f)
      
  //This rule will rotate the camera to look right
  rule Rotation =
    //Waits until the key D is being pressed
    wait Input.GetKey(KeyCode.D)
    //We compute the direction of the camera angle, by an amount of speed. 
    //This function is provided by unity.
    yield Quaternion.Euler(0.0f, PlusSpeed , 0.0f) *
    UnityCamera.Rotation * Quaternion.Euler(0.0f, 0.0f, 0.0f)
//------- Rotate up and down
  //This rule will rotate the camera to look up
  rule Rotation =
    //Waits until the key S is being pressed
    wait Input.GetKey(KeyCode.S)
    //We compute the direction of the camera angle, by an amount of speed. 
    //This function is provided by unity.
    yield Quaternion.Euler(0.0f, 0.0f , 0.0f) *
    UnityCamera.Rotation * Quaternion.Euler(PlusSpeed, 0.0f, 0.0f)

  //This rule will rotate the camera to look down
  rule Rotation =
    //Waits until the key W is being pressed
    wait Input.GetKey(KeyCode.W)
    //We compute the direction of the camera angle, by an amount of speed. 
    //This function is provided by unity.
    yield Quaternion.Euler(0.0f, 0.0f , 0.0f) *
    UnityCamera.Rotation * Quaternion.Euler(MinusSpeed, 0.0f, 0.0f)

  //MainCamera Constructor
  Create() = 
    {
      UnityCamera = UnityCamera.Find()//Finds the maincamera in the unity scene
      PlusSpeed = 2.0f// Rotation speed by positive number
      MinusSpeed = -2.0f//Rotation Speed by negative number
      MaxVelocity = 8.0f//Maximum Velocity/Speed
  }
}
```