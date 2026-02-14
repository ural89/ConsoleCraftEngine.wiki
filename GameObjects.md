# GameObject

## Creating GameObject class
To create GameObject class, you must inherit GameObject class.
Your header file should look like this:

``` cpp
#pragma once
#include "GameObject.h"
class YourGameObject : public GameObject{
public:
    YourGameObject(class Scene &scene) : GameObject("YourGameObjectName", scene) {}
}
```

## Adding GameObject to scene


You can create GameObject from [Scene](https://github.com/ural89/ConsoleCraftEngine/wiki/Scene)

You can either create simple game objects with calling:

``` cpp
CreateGameObject("GameObject name", Vector(0,0));
``` 

or you can create your game object class like this:

``` cpp
AddGameObject(new ExampleGameObject(*this), Vector2(5,5));
```
## Moving GameObject
Every GameObject contains a `transform` struct. 
You can move GameObject by:
``` cpp
transform.MovePosition(x, y);
```
Also you can set a parent transform for a GameObject's transform:
``` cpp
auto weeapon = new Weapon(GetCurrentScene());
weapon->transform.SetParent(player->transform);
```
in this example player will be parent of weapon. 
So when player moves, weapon will move with it keeping its local position.

## Sprite
You can set a sprite for a GameObject:
``` cpp
Sprite sprite = {
        {4, 4, 4},
        {1, 0, 1},
        {1, 2, 1},
    };
SetSprite(sprite);

```
each number represents a different color. 0 means no character.
## Methods

### Destroy()
Call this to destroy GameObject.

### SetRenderable(bool)
Set this false to not to render (hide) GameObject.

### GetComponent()
To get a reference for a component of this GameObject.

### Scene &GetCurrentScene()
You can get a reference to scene where this GameObject is

## Virtual Methods

### Init()
This is called once after GameObject is created.

### Update(float deltaTime)
This is called per frame.

### OnCollided(GameObject &other)
This is called when this GameObject collides with other GameObject.

### OnCollidedBorder(int border)
This is called if GameObject collides with window border.
``` cpp
const int LEFTBORDER = 0;
const int TOPBORDER = 1;
const int RIGHTBORDER = 2;
const int BOTTOMBORDER = 3;
```


## Adding Components
You can add component either:

``` cpp
AddComponent<YourComponent>();
```
or 
``` cpp
yourComponent = new YourComponent(*this); //this refers to GameObject (the owner of the component)
AddComponent(yourComponent);
```


