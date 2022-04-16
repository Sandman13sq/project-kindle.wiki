# Creating New Entities

## Setup

To start, create an empty object. Add a new script component onto it and name it 'Entity_(something)'.
- All Entity scripts should contain the prefix "Entity_".  

Make the script class inherit from the Entity bass class. Save and return to Unity to view inspector changes.

![Image](https://github.com/Dreamer13sq/project-kindle/blob/main/ref/entity-guide/2.png)
---
An entity functions as a collection of objects:  

**Root** - An empty that is the root object of an entity. The `Entity` script is set here. Uses the `Entity` layer.    
**Sprite** - An object with the `Sprite Renderer` component.  
**World** - An object with some `Collider 2D` component used for world collisions.  
**Hitbox** - An object with some `Collider 2D` component used for dealing damage. Uses the `Hitbox` layer.  
**Hurtbox** - An object with some `Collider 2D` component used for receiving damage. Uses the `Hurtbox` layer.  

- The Sprite, Hitbox, Hurtbox, and World objects are all optional.
  - If present, they must be parented to the Root object and set in the Entity Script's appropriate inspector fields.  Inspector fields can share colliders, but is not recommended.
  - If a component is absent or disabled, the entity can be given special properties such as ignoring world collisions and phasing through walls.

- Objects are separated so that their positions and collision boxes can be moved and manipulated as a whole with the Root object (used most of the time) or individually (like shaking the sprite when taking damage).
  - When moving an individual component, use `transform.localPosition` instead of `transform.position`
- Objects being separated also allows each object to act in different layers:
  - Along with the Collision object, world geometry also uses on the `World` layer.
- Colliders get a `Parent_Entity` component attached with a reference to the Root entity's `Entity` script in the Awake() function.
  - The `Parent_Entity` component no longer needs to be set manually.

Creating a new tab and locking it helps in setting the inspector variables:

![Image](https://github.com/Dreamer13sq/project-kindle/blob/main/ref/entity-guide/lock-panel-example.gif)

When the new entity's base is set up, drag its root to the project folder to save it as a prefab for instancing.  
NOTE: When editing an entity's global values be sure to check that you're in **prefab edit** mode.



---
