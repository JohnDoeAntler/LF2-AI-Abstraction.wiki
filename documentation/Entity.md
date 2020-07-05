An Info object wrapper, it is used to identify the object state in OOP way. It also extends the [Position](https://github.com/JohnDoeAntler/LF2-AI-Abstraction/wiki/Position) class thus it could also invoke position's member method.

- [Constructor](#constructor)
  - [Initializing via Info object](#initializing-via-info-object)
  - [Initializing via game number](#initializing-via-game-number)
- [Properties](#properties)
- [Methods](#methods)
  - [getId](#getid)
  - [getNum](#getnum)
  - [isFacing](#isfacing)
    - [Without parameter](#without-parameter)
    - [With parameter](#with-parameter)
  - [getWaitCounter](#getwaitcounter)
  - [getFrame](#getframe)
  - [getState](#getstate)
  - [getType](#gettype)
  - [getHp](#gethp)
  - [getMp](#getmp)
  - [getBlink](#getblink)
  - [getTeam](#getteam)
  - [getWeaponHeld](#getweaponheld)
  - [getWeaponType](#getweapontype)
  - [getCTimer (PLEASE NOTE THAT IT WILL ONLY WORKS IN MY DDRAW.DLL)](#getctimer-please-note-that-it-will-only-works-in-my-ddrawdll)
  - [isPlayer](#isplayer)
  - [isStanding](#isstanding)
  - [isWalking](#iswalking)
  - [isRunning](#isrunning)
  - [isAttacking](#isattacking)
  - [isJumping](#isjumping)
  - [isDashing](#isdashing)
  - [isDashAttacking](#isdashattacking)
  - [isFlipping](#isflipping)
  - [isRolling](#isrolling)
  - [isDefending](#isdefending)
  - [isBrokenDefend](#isbrokendefend)
  - [isCatching](#iscatching)
  - [isCaught](#iscaught)
  - [isInjured](#isinjured)
  - [isFalling](#isfalling)
  - [isFrozen](#isfrozen)
  - [isLying](#islying)
  - [isStunned](#isstunned)
  - [isDrinking](#isdrinking)
  - [isOnFire](#isonfire)
  - [isSkilling](#isskilling)
  - [isAttackable](#isattackable)
- [Snippets](#snippets)

# Constructor

## Initializing via Info object

you could wrap the target by just passing in the Info object.

The recommended method to instantiate Entity object: [click here](https://github.com/JohnDoeAntler/LF2-AI-Abstraction/blob/master/examples/spamming_arrow_henry.as#L5-L10).

```angelscript
Entity(Info@ info);

// examples
Entity@ e1 = Entity(self);
Entity@ e2 = Entity(target);
```

## Initializing via game number

you could wrap the target by filling in the target's object number.

The recommended method to instantiate Entity object: [click here](https://github.com/JohnDoeAntler/LF2-AI-Abstraction/blob/master/examples/spamming_arrow_henry.as#L5-L10).

```angelscript
Entity(int num);

// examples
Entity@ e1 = Entity(self.num);
Entity@ e2 = Entity(target.num);
```

# Properties

No property available.

# Methods

## getId

it will return a object id of the wrapping object.

```angelscript
entity.getId();
```

## getNum

it will return a object number of the wrapping object.

```angelscript
entity.getNum();
```

## isFacing

### Without parameter

true if facing to left, false if facing to right.

```angelscript
entity.isFacing();
```

### With parameter

true if entity 1 is facing to entity 2, false if entity 1 is not facing to entity 2.

```angelscript
e1.isFacing(e2);
```

## getWaitCounter

it will return the wait counter of current frame.

```angelscript
entity.getWaitCounter();
```

## getFrame

it will return the current frame of the wrapping object.

```angelscript
entity.getFrame();
```

## getState

it will return the current state of the wrapping object.

```angelscript
entity.getState();
```

## getType

it will return the object type of the wrapping object.

```angelscript
entity.getType();
```

## getHp

it will return the current hp of the wrapping object.

```angelscript
entity.getHp();
```

## getMp

it will return the current mp of the wrapping object.

```angelscript
entity.getMp();
```

## getBlink

it will return the current blink of the wrapping object.

```angelscript
entity.getBlink();
```

## getTeam

it will return the team of the wrapping object.

```angelscript
entity.getTeam();
```

## getWeaponHeld

it will return the object id of the weapon holding from the wrapping object.

```angelscript
entity.getWeaponHeld();
```

## getWeaponType

it will return the object type of the weapon holding from the wrapping object.

```angelscript
entity.getWeaponType();
```

## getCTimer (PLEASE NOTE THAT IT WILL ONLY WORKS IN MY DDRAW.DLL)

it will return the catch timer of the wrapping object.

```angelscript
entity.getCTimer();
```

## isPlayer

return true if current object is controlled by player.

```angelscript
entity.isPlayer();
```

## isStanding

return true if current object is standing

```angelscript
entity.isStanding();
```

## isWalking

return true if current object is walking

```angelscript
entity.isWalking();
```

## isRunning

return true if current object is running

```angelscript
entity.isRunning();
```

## isAttacking

return true if current object is attacking

```angelscript
entity.isAttacking();
```

## isJumping

return true if current object is jumping

```angelscript
entity.isJumping();
```

## isDashing

return true if current object is dashing

```angelscript
entity.isDashing();
```

## isDashAttacking

return true if current object is dash attacking

```angelscript
entity.isDashAttacking();
```

## isFlipping

return true if current object is flipping

```angelscript
entity.isFlipping();
```

## isRolling

return true if current object is rolling

```angelscript
entity.isRolling();
```

## isDefending

return true if current object is defending

```angelscript
entity.isDefending();
```

## isBrokenDefend

return true if current object is broken defend

```angelscript
entity.isBrokenDefend();
```

## isCatching

return true if current object is catching someone.

```angelscript
entity.isCatching();
```

## isCaught

return true if current object is caught

```angelscript
entity.isCaught();
```

## isInjured

return true if current object is injured

```angelscript
entity.isInjured();
```

## isFalling

return true if current object is falling

```angelscript
entity.isFalling();
```

## isFrozen

return true if current object is frozen

```angelscript
entity.isFrozen();
```

## isLying

return true if current object is lying

```angelscript
entity.isLying();
```

## isStunned

return true if current object is stunned

```angelscript
entity.isStunned();
```

## isDrinking

return true if current object is drinking sth

```angelscript
entity.isDrinking();
```

## isOnFire

return true if current object is on fire

```angelscript
entity.isOnFire();
```

## isSkilling

return true if current object is performing skill action

```angelscript
entity.isSkilling();
```

## isAttackable

return true if current object is attackable

```angelscript
entity.isAttackable();
```

# Snippets

No snippet available.
