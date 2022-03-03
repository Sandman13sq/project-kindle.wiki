# Entity Structure

## Objects

**Root** - An empty that is the root object of an entity. The `Entity` script is set here.  
**Sprite** - An object with the `Sprite Renderer` component.  
**Hitbox** - An object with some `Collider 2D` component used for damaging the player on contact.  
**Hurtbox** - An object with some `Collider 2D` component used for damaging the entity on contact.  
**Collision** - An object with some `Collider 2D` component used for tile/world collisions.  

- The Sprite, Hitbox, Hurtbox, and Collision objects are all optional.
  - If present, they must be parented to the Root object and set in the Entity Script's appropriate inspector fields.  Inspector fields can share colliders, but is not recommended.
  - If a component is absent or disabled, the entity can be given special properties such as ignoring collisions.

- Objects are separated so that their positions and collision boxes can be moved and manipulated as a whole with the Root object (used most of the time) or individually (like shaking the sprite when taking damage).
    - When moving an individual component, use `transform.localPosition` instead of `transform.position`

- Non-root objects need a `Parent_Entity` component attached with a reference to the Root entity's `Entity` script.