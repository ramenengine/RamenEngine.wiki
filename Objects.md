RAMEN uses a "unified object system" for its dynamic objects.  When we refer to an object in the context of a game object or GUI object, this is the kind of object we are referring to.  Several kinds of objects fall into this family.

- Game objects
- Particles 
- GUI objects
- Disembodied tasks

Every object uses the same data structure making them intrinsically polymorphic and very flexible in terms of what is thought of conventionally as "inheritance".  This makes it somewhat similar to interpreted, dynamic languages like Lua, but RAMEN's objects do not have dynamic properties.  Instead we simply add properties to a kind of global class, allowing object access to be fast.

The regular word for declaring new object properties is simply `field ( size -- <name> )`.  There is also a shorthand for `cell field` called `var`.  These properties are "indirectly addressed".  Instead of accessing properties of an object on the stack, they use a pointer called `me`.  This setup is more convenient in a scripting situation and relieves you of a lot of stack juggling.  

You can also declare "external properties", with `xfield` and `xvar`.  These use T as the base address.

Should you need to access indirect properties and other `me`-dependent words in relation to T, there is `-> ( obj -- <word> )`.  

You can change the value of `me` with `as ( obj -- )`.  You can also save and restore it with `{` and `}`.

The next field offset is kept in a variable called `used`.



## Common fields

| Fields  |  Type  |  Description  |
|---|---|---|
| `en`  |  flag  |  Marks the object as active.  If off, the object should be considered "free".  |
| `ola`  |  adr |  Object List address.  Internal. |
| `x y`  |  fixed |  Object position vector |
| `vx vy` | fixed | Object velocity vector |
| `hidden` | flag | Marks object as hidden |
| `drw beha` | code adr | Define drawing code and game logic. |

## Static declaration and allocation

## Dynamic declaration and allocation

## Itteration

## Defining behavior and graphics

## Roles