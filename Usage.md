## Preface

I'm going to be referring to the variables needed to track what is happening in the current frame as a "Game State".  
Given that you will need to save copies of these variables in order to remember an older game state in case of a rewind, I suggest inserting all this variables inside of a GamaState table so that you can easily copy the contents without the need to constantly update the code when a new variable needs to be tracked.

***NOTE***: If you do choose to use this approach you will need to DeepCopy the table rather than using the assignment operator (=), , even though it is used in the code snippets, as that merely creates an Alias for the same table rather than a copy.

## Usage

In order to properly synchronize your modded data with the actual game state you should keep track of 3 "Game States":
1. RewindState
2. PreviousFloorState
3. PhantomRewindState
4. PreCurseRoomDamageHealthState (Only track this if you need information about the player's health)  
(You can technically not track PreCurseRoomDamageHealthState, and only track PhantomRewindState, more on the
mini-rant at **Save_Pre_Curse_Damage_Health**)

I'm also going to be referring to the current variables you are tracking as the CurrentGameState

When any of these variables should be updated the **ON_GLOWING_HOURGLASS_GAME_STATE_UPDATE** Custom Callback will fire.  
Specifically the Callback fires during **MC_POST_NEW_ROOM** and only during specific situations (HourglassUpdate is of Type "Save_Pre_Room_Clear_State" and "Save_Pre_Curse_Damage_Health") it will fire during **MC_PRE_SPAWN_CLEAN_AWARD** and **MC_ENTITY_TAKE_DMG** respectively.

The way the data is supposed to be updated depends on the type of *HourglassUpdate*

### New_Session

Occurs once every play session, either when starting a New run or when Continuing a run in which the CanStartTrueCoop flag is still enabled

```lua
    RewindState = CurrentGameState
    PreviousFloorState = nil
    PhantomRewindState = nil
```

### Continued_Session

Occurs once every play session when Continuing a run in which the CanStartTrueCoop flag is disabled

```lua
    RewindState = CurrentGameState
    PreviousFloorState = CurrentGameState
    PhantomRewindState = nil
```

### New_State

If you need to track health remember to read the *ShouldOverwriteHealthState* function argument

```lua
    RewindState = CurrentGameState
    PreviousFloorState = CurrentGameState
    PhantomRewindState = nil

    -- add this if you need to track the player's health
    if ShouldOverwriteHealthState then
        RewindState.Health = PreCurseRoomDamageHealthState
        PreviousFloorState.Health = PreCurseRoomDamageHealthState
    end
```

### New_State_Warped

If you need to track health remember to read the *ShouldOverwriteHealthState* function argument

```lua
    if PhantomRewindState then
        RewindState = PhantomRewindState
        PreviousFloorState = PhantomRewindState
    end
    PhantomRewindState = CurrentGameState
```

### Rewind_Previous_Room

Make the callback function read the *WasPreviousFloorStateNull* function argument

```lua
    CurrentGameState = RewindState
    PhantomRewindState = nil

    if WasPreviousFloorStateNull then
        PreviousFloorState = nil
    else
        PreviousFloorState = RewindState -- This is important
    end
```

### Rewind_Current_Room

Functionally the same as Rewind_Previous_Room except that it is unnecessary to update the PreviousFloorState

```lua
    CurrentGameState = RewindState
    PhantomRewindState = nil
```

### New_Stage

```lua
    RewindState = CurrentGameState
    PhantomRewindState = nil
```

### New_Absolute_Stage

The only difference between this and New_Stage is that this only occurs when PreviousFloorState is null when
performing a stage transition, and the player can therefore never rewind back to the previous floor.
Attempting a rewind here will trigger the Failed_Stage_Return HourglassUpdate

```lua
    RewindState = CurrentGameState
    PreviousFloorState = nil -- Technically unnecessary as for this event to occur the state must already be nil
    PhantomRewindState = nil
```

### Previous_Stage_Last_Room

```lua
    CurrentGameState = PreviousFloorState
    RewindState = PreviousFloorState
    PhantomRewindState = nil
```

### Previous_Stage_Penultimate_Room

The only difference between this and Previous_Stage_Last_Room is that when this executes you are sent to the Penultimate_Room you were in before you left the floor, regardless of whether the room was cleared or not
(if the penultimate room was an uncleared Boss Room you will be sent there).

This specific scenario occurs ONLY if the last room transition before the Stage Transition was from anywhere to
a CLEARED and VISITED room.

EXCEPT that this rule is broken if the stage transition is done using Forget Me Now, in which case you get the
Previous_Stage_Last_Room update type (What the f**k?)

```lua
    CurrentGameState = PreviousFloorState
    RewindState = PreviousFloorState
    PhantomRewindState = nil
```

### Failed_Stage_Return

It's essentially a Reskinned Rewind_Current_Room (This only occurs if PreviousFloorState = nil / when you can still start True Coop).

```lua
    RewindState = CurrentGameState
    PreviousFloorState = nil
    PhantomRewindState = nil
```

### Save_Pre_Room_Clear_State

Triggered during **MC_PRE_SPAWN_CLEAN_AWARD**

```lua
    PreviousFloorState = CurrentGameState
    PhantomRewindState = CurrentGameState
```

### Save_Pre_Curse_Damage_Health

Triggered ONLY during the FIRST **MC_ENTITY_TAKE_DMG** where the player is damaged by a Curse Door

```lua
    PreviousFloorState = CurrentGameState
    PhantomRewindState = CurrentGameState
    PreCurseRoomDamageHealthState = CurrentGameState
```

After these two last update types I'm almost convinced that PreCurseRoomDamageHealthState and PreviousFloorState
are the same thing as PhantomRewindState ... I think?

Except that in the case of regular (non-warp) Room transitions from or to a Curse Room only the Health is copied from PhantomRewindState and nothing else

I literally discovered this "Phantom" Rewind State, like 1 hour ago as I was writing the documentation for what
were 12 states (now 13), so bear in mind that you probably don't need to save 4 separate tables, but just 2 ... maybe?

Still this approach works for all the cases that I have discovered, so at worst it's just memory inefficient, but it works

I wanna go to bed