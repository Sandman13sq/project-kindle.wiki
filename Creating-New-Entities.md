# Creating New Entities

## Setup

To start, create an empty object. Add a new script component onto it and name it 'Entity_(something)'.
- All Entity scripts should contain the prefix "Entity_".  

Make the script class inherit from the Entity bass class. Save and return to Unity to view inspector changes.

![Image](https://github.com/Dreamer13sq/project-kindle/blob/ref-entity-structure/ref/entity-guide/2.png)
---
An entity functions as a collection of objects:  

**Root** - An empty that is the root object of an entity. The `Entity` script is set here.  
**Sprite** - An object with the `Sprite Renderer` component.  
**Hitbox** - An object with some `Collider 2D` component used for damaging the player on contact. Uses the `Hitbox` layer.  
**Hurtbox** - An object with some `Collider 2D` component used for damaging the entity on contact. Uses the `Hurtbox` layer.  
**Collision** - An object with some `Collider 2D` component used for tile/world collisions. Uses the `World` layer.  

- The Sprite, Hitbox, Hurtbox, and Collision objects are all optional.
  - If present, they must be parented to the Root object and set in the Entity Script's appropriate inspector fields.  Inspector fields can share colliders, but is not recommended.
  - If a component is absent or disabled, the entity can be given special properties such as ignoring collisions.

- Objects are separated so that their positions and collision boxes can be moved and manipulated as a whole with the Root object (used most of the time) or individually (like shaking the sprite when taking damage).
  - When moving an individual component, use `transform.localPosition` instead of `transform.position`
- Objects being separated also allows each object to act in different layers:
  - Along with the Collision object, world geometry also uses on the `World` layer.
- Non-root objects need a `Parent_Entity` component attached with a reference to the Root entity's `Entity` script.

Creating a new tab and locking it helps in setting the inspector variables:

![Image](https://github.com/Dreamer13sq/project-kindle/blob/ref-entity-structure/ref/entity-guide/lock-panel-example.gif)

When the new entity's base is set up, drag its root to the project folder to save it as a prefab for instancing.  
NOTE: When editing an entity's global values be sure to check that you're in **prefab edit** mode.



---
