***
| ***[Home](https://github.com/vs-team/casanova-mk2/wiki/Home)*** | 
***[Workshop-Materials](https://github.com/vs-team/casanova-mk2/wiki/Workshop)*** | 
***[Demos and Samples](https://github.com/vs-team/casanova-mk2/wiki/Casanova Samples and Demos)*** 
***
# Introduction
Here we will describe how the **proxy** of **Casanova** works. Before introducing the **Casanova Proxy**, if you don’t understand the relationship between **Components** and **gameObjects**, read the [Components](http://docs.unity3d.com/Manual/TheGameObject-ComponentRelationship.html) and [gameObjects](http://docs.unity3d.com/Manual/GameObjects.html) page first. [Here](http://docs.unity3d.com/Manual/UsingComponents.html) you can find additional information about using **Components**. In the end we will supply you with possible ways to write your own **proxy** in **Casanova** for **finding** and **instantiating** **gameObjects** in **Unity**. Code to **manipulate** the **transform** of a **gameObject** with use of **Casanova proxy** will also be provided.

# Proxy
The **proxy** we will be using in this introduction is named **UnityMyCube**. By **proxy** we mean that we will attach the **connection string** between the **Cube Logic** in **Casanova** and **MyCube** **GameObject** in **Unity**. **UnityMyCube** serves as a **connection** where **Casanova** is able to **interact** with **MyCube** through the connection that **UnityMyCube** lays.

![Proxy](http://home.deds.nl/~skypooh/img/ProxyCasanova.PNG)

Since **Unity** is based on **Components**. Every **entity** in unity implements a series of **components** that specify some **properties** of the **entity**. Every entity in unity got one transform component. **MyCube** is the **gameObject** itself, the **proxy** is named **UnityMyCube** (which will also resemble a **component!**). The **root** for all **components** of an **entity** is called **gameObject**. So the structure would look as follow.

![Proxy](http://home.deds.nl/~skypooh/img/UnityComponents.PNG)

# Casanova Proxy – Finding and Moving MyCube
In this section we will provide you with a sample code to **move** and **find** **MyCube** with use of **Casanova proxy (UnityMyCube)**. This is done by the following the steps below.

## Moving MyCube – Attaching the proxy (1)
For **moving** a **cube** using **Casanova**, we must first **add** the **proxy** as a **component** to the **gameObject**. This is done by the following steps:

* Click on **MyCube** and on the Inspector windows click on **Add Component->New Script**

* Name the script **UnityMyCube** and make sure that the language is C#

![Attaching the proxy](http://home.deds.nl/~skypooh/img/AddingScript.PNG)

## Moving MyCube – UnityMyCube.Position (2)
Now we need to make the **proxy** able to get the **position** of **MyCube** to use it later in **Casanova**, and at the same time we want to hide the complexity Unity library.

* Double click the just created **script** in **Unity** (At the Project tab, click **Assets** and **UnityMyCube.cs** script will be visible). Visual studio should appear

* On Visual studio open the tab **View** and then click on **Solution Explorer**, then on the solution explorer follow the tree solution:  **Solution ‘MyFirstSample’(projects) -> MyFirstSample.CSharp-> Assets-> UnityCube.cs**

* The windows that just opened is called **code inspector**

![Code inspector](http://home.deds.nl/~skypooh/img/UnityMyCubeInspector.PNG)

* In the **code inspector** of **UnityMyCube** add a **property** named **Position** of **type Vector3**, which **sets** and **gets** the **position** of the **transform component** of **MyCube**

![Position property in proxy](http://home.deds.nl/~skypooh/img/UnityMyCubePosition.PNG)

In the next step we will show you how to **manipulate MyCube Position** with use of **UnityMyCube** as **proxy**. 

## Moving MyCube – Finding/Instantiating MyCube (3)
Before moving to **Casanova**, we need to add to add a **static method** that finds and returns **MyCube** from the **Unity Scene** (remember that we are hiding Unity library under a logical interface).

### Find()

![Static Find method](http://home.deds.nl/~skypooh/img/UnityMyCubeFind.PNG)

* **Find()** does the following:

```C++
  public static UnityMyCube Find()
  {
    return GameObject.Find("/MyCube").GetComponent<UnityMyCube>();
  }
```

   1. **Searches** for a **GameObject** called “MyCube”, among all possible objects in the Scene

   2. **Selects** and returns the component, among all possible components in the **selected gameObject**, whose type is **UnityMyCube** (Note that we added **UnityMyCube** as a component to **MyCube** in step 1). The returned **component** is now able to **interact** with the **position of MyCube**


Now we will show you how to write a simple line to manipulate the Position of MyCube with Casanova.

### Moving MyCube – Casanova (4)
We will now provide a sample code for a moving cube in Casanova, using the **Find()** method.

* Inside the Asset folder, open **World.cnv**

* And **copy** the following inside (overwriting what’s already inside starting from **worldEntity**):

```C++
worldEntity World = {
  Cube       : Cube
  Create() = 
    { Cube = Cube.Create() }
}

entity Cube = {
  inherit UnityMyCube
  rule Position = yield Position + new Vector3(0.05f, 0.0f, 0.0f)
  Create() =
    { UnityMyCube = UnityMyCube.Find() }
}
```

In the following image you can follow the way the **proxy** interacts with the Transform component. The proxy sends the Logic to gameObject, gameObject updates the **Transform** with the **Casanova proxy logic** (note that we made a property called Position in UnityMyCube, which sets and gets the transform.position of the gameObject it’s attached to).

![Casanova Proxy Interaction](http://home.deds.nl/~skypooh/img/CasanovaProxyInteraction.PNG)

### Extra - Instantiating (5)
In case we’re using **prefabs**, we need to add to add a **static method** that **creates and returns** **MyCube** from the **Unity Scene**.

### Instantiate()

![Static Instantiate method](http://home.deds.nl/~skypooh/img/UnityMyCubeInstantiate.PNG)

* **Instantiate()** does the following:

```C++
  public static UnityMyCube Instantiate()
  {
    var _object = GameObject.Instantiate(Resources.Load("MyCube"), 
      Random.insideUnitSphere, Quaternion.identity) as GameObject;

    return _object.GetComponent<UnityCube>();
  }
```

   1. **Creates** a **GameObject** called “MyCube” by **loading** the _prefab_ from the folder called “**Resources**”

   2. **Upon instantiate**, **returns** the **component**, among all possible components in the **created gameObject**, whose type is **UnityMyCube**. The **returned component** is now able to interact with the position of MyCube

Then your **World.cnv** file should look like this:
```C++
worldEntity World = {
  Cube       : Cube
  Create() = 
    { Cube = Cube.Create() }
}

entity Cube = {
  inherit UnityMyCube
  rule Position = yield Position + new Vector3(0.05f, 0.0f, 0.0f)
  Create() =
    { UnityMyCube = UnityMyCube.Instantiate() }
}
```
***