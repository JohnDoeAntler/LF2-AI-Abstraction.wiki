A class that assists the calculation of position prediction and direction determination.

- [Constructor](#constructor)
  - [Initializing via coordinates](#initializing-via-coordinates)
  - [Initializing via Info object](#initializing-via-info-object)
  - [Initializing via object number](#initializing-via-object-number)
- [Properties](#properties)
  - [x](#x)
  - [y](#y)
  - [z](#z)
  - [vx](#vx)
  - [vy](#vy)
  - [vz](#vz)
- [Methods](#methods)
  - [getX](#getx)
  - [getY](#gety)
  - [getZ](#getz)
  - [getVx](#getvx)
  - [getVy](#getvy)
  - [getVz](#getvz)
  - [isLeftOf](#isleftof)
  - [isRightOf](#isrightof)
  - [isTopOf](#istopof)
  - [isBottomOf](#isbottomof)
  - [isApproaching](#isapproaching)
  - [isLeaving](#isleaving)
  - [distanceTo](#distanceto)
  - [distanceToSelf](#distancetoself)
  - [distanceToBoundary](#distancetoboundary)
  - [inRangeX (Not Recommended)](#inrangex-not-recommended)
  - [inRangeY (Not Recommended)](#inrangey-not-recommended)
  - [inRangeZ (Not Recommended)](#inrangez-not-recommended)
  - [inProjectileRange (Not Recommended)](#inprojectilerange-not-recommended)
  - [toString](#tostring)
- [Operator Overloading](#operator-overloading)
- [Snippets](#snippets)

# Constructor

## Initializing via coordinates

```angelscript
Position(int x, int y, int z);

// examples
Position@ p1 = Position(1, 1, 1);
```

## Initializing via Info object

Usually, you should use [TargetLoader](https://github.com/JohnDoeAntler/LF2-AI-Abstraction/wiki/TargetLoader) to receive [Entity](https://github.com/JohnDoeAntler/LF2-AI-Abstraction/wiki/Entity) class which extends from Position.  
Directly instantiating Position class is not recommended.

```angelscript
Position(Info@ info);

// examples
Position@ p1 = Position(self);
Position@ p2 = Position(target);
```

## Initializing via object number

Usually, you should use [TargetLoader](https://github.com/JohnDoeAntler/LF2-AI-Abstraction/wiki/TargetLoader) to receive [Entity](https://github.com/JohnDoeAntler/LF2-AI-Abstraction/wiki/Entity) class which extends from Position.  
Directly instantiating Position class is not recommended.

```angelscript
Position(int num);

// examples
Position@ p1 = Position(self.num);
Position@ p2 = Position(target.num);
```

# Properties

## x

```angelscript
// examples
class DerivedPosition : Position {
  void example () {
    this.x = ...;
  }
}
```

## y

```angelscript
// examples
class DerivedPosition : Position {
  void example () {
    this.y = ...;
  }
}
```

## z

```angelscript
// examples
class DerivedPosition : Position {
  void example () {
    this.z = ...;
  }
}
```

## vx

```angelscript
// examples
class DerivedPosition : Position {
  void example () {
    this.vx = ...;
  }
}
```

## vy

```angelscript
// examples
class DerivedPosition : Position {
  void example () {
    this.vy = ...;
  }
}
```

## vz

```angelscript
// examples
class DerivedPosition : Position {
  void example () {
    this.vz = ...;
  }
}
```

# Methods

## getX

it will return the x coordinate of current wrapped object.

```angelscript
position.getX();
```

## getY

it will return the y coordinate of current wrapped object.

```angelscript
position.getY();
```

## getZ

it will return the z coordinate of current wrapped object.

```angelscript
position.getZ();
```

## getVx

it will return the x velocity of current wrapped object.

```angelscript
position.getVx();
```

## getVy

it will return the y velocity of current wrapped object.

```angelscript
position.getVy();
```

## getVz

it will return the z velocity of current wrapped object.

```angelscript
position.getVz();
```

## isLeftOf

return a boolean value of checking whether current object is to the left of specified object.

```angelscript
isLeftOf(Position@ pos);

// examples
p1.isLeftOf(p2);
```

## isRightOf

return a boolean value of checking whether current object is to the right of specified object.

```angelscript
isRightOf(Position@ pos);

// examples
p1.isRightOf(p2);
```

## isTopOf

return a boolean value of checking whether current object is to the top of specified object.

```angelscript
isTopOf(Position@ pos);

// examples
p1.isTopOf(p2);
```

## isBottomOf

return a boolean value of checking whether current object is to the bottom of specified object.

```angelscript
isBottomOf(Position@ pos);

// examples
p1.isBottomOf(p2);
```

## isApproaching

return a boolean value of checking whether current wrapped object is approaching (x-axis) to the specified object.

```angelscript
isApproaching(Position@ pos);

// examples
p2.isApproaching(p1); // check whether p2 is approaching to p1.
```

## isLeaving

return a boolean value of whether current wrapped object is leaving (x-axis) to the specified object.

```angelscript
isLeaving(Position@ pos);

// examples
p2.isLeaving(p1); // check whether p2 is escaping from p1
```

## distanceTo

return the distance between current wrapped object and specified object.

further reading: [Distance](https://github.com/JohnDoeAntler/LF2-AI-Abstraction/wiki/Distance)

```angelscript
distanceTo(Position@ pos);

// examples
p1.distanceTo(p2);
```

## distanceToSelf

return the distance between current wrapped object and AI itself.

further reading: [Distance](https://github.com/JohnDoeAntler/LF2-AI-Abstraction/wiki/Distance)

```angelscript
distanceToSelf();

// examples
p1.distanceToSelf();
```

## distanceToBoundary

return the distance between current wrapped object and boundary.

```angelscript
distanceToBoundary();

// examples
p1.distanceToBoundary();
```

## inRangeX (Not Recommended)

return a boolean value of checking whether the specified object is in the given x-axis range of current object.

```angelscript
inRangeX(Position@ pos, int val);

// examples
if (p1.inRangeX(p2, 50)) { // mocking character punching range
  A();
}
```

## inRangeY (Not Recommended)

return a boolean value of checking whether the specified object is in the given y-axis range of current object.

```angelscript
inRangeY(Position@ pos, int val);

// examples
if (p1.inRangeY(p2, 30)) { // mocking character punching range
  A();
}
```

## inRangeZ (Not Recommended)

return a boolean value of checking whether the specified object is in the given z-axis range of current object.

```angelscript
inRangeZ(Position@ pos, int val);

// examples
if (p1.inRangeZ(p2, 14)) { // mocking character punching range
  A();
}
```

## inProjectileRange (Not Recommended)

return a boolean value of checking whether the specified object is in the tangent scope of current object.

```angelscript
inProjectileRange(Position@ pos, int x, int z);
inProjectileRange(Position@ pos, int x, int z, int zwidth, int offset);

// examples

// mocking henry normal arrow range
// p1 = henry/enemy (the order is not important)
// p2 = enemy/henry (the order is not important)
// 428 = max arrow attack range of x-axis
// 45 = max arrow attack range of z-axis
if (p1.inProjectileRange(p2, 428, 45)) {
  A();
}

// mocking henry normal arrow range
// p1 = henry/enemy (the order is not important)
// p2 = enemy/henry (the order is not important)
// 373 = max arrow attack range of x-axis
// 45 = max arrow attack range of z-axis
// 14 = zwidth of arrow itr
// 55 = the x-axis offset of the arrow spawning position
if (p1.inProjectileRange(p2, 373, 45, 14, 55)) {
  A();
}
```

## toString

return a nicely-formatted string.

```angelscript
toString();

// examples
p1.toString();
```

# Operator Overloading

```angelscript
Position@ multiplication = p1 * p2;
```

# Snippets

No Snippets available.
