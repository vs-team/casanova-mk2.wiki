# Introduction
Here we will describe how the proxy of Casanova works. Before introducing the Casanova Proxy, if you don’t understand the relationship between Components and gameObjects, read the [Components](http://docs.unity3d.com/Manual/TheGameObject-ComponentRelationship.html) and [gameObjects](http://docs.unity3d.com/Manual/GameObjects.html) page first. [Here](http://docs.unity3d.com/Manual/UsingComponents.html) you can find additional information about using Components. In the end we will supply you with possible ways to write your own proxy in Casanova for finding and instantiating gameObjects in Unity. Code to manipulate the transform of a gameObject with use of Casanova proxy will also be provided.

# Proxy
The proxy we will be using in this introduction is named UnityMyCube. By proxy we mean that we will attach the connection string between the Cube Logic in Casanova and MyCube GameObject in Unity. UnityMyCube serves as a connection where Casanova is able to interact with MyCube through the connection that UnityMyCube lays.


![Proxy](http://home.deds.nl/~skypooh/img/ProxyCasanova.PNG)

Since Unity is based on Components. Every entity in unity implements a series of components that specify some properties of the entity. Every entity in unity got one transform component. MyCube is the gameObject itself, the proxy is named UnityMyCube (which will also resemble a component). The root for all components of an entity is called gameObject. So the structure would look as follow.

![Proxy](http://home.deds.nl/~skypooh/img/UnityComponents.PNG)


**Under construction!**