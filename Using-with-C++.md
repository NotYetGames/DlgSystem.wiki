# [Example C++ Tutorial ](/Example-Tutorial-C--)

# TL;DR C++ Short Integration Guide

1. Check `IDlgParticipant.h`. Your characters and NPC-s have to implement it.
2. Check `DlgManager.h`. You will be able to start a dialogue using the static functions there.
3. Check `DlgContext.h`. You will use a context instance to control the dialogue.
4. Check `DlgMemory.h`. You might need to serialize the HistoryMap member variable.


# Build.cs

In your `PROJECT.Build.cs` file add `DlgSystem` to `PrivateDependencyModuleNames`.

# Create Dialogue Values Struct

This will be used for the Dialogue Values based Conditions and Events.

If you don't want to use the Class based (reflection) variables or the custom events/conditions.

```cpp
USTRUCT(BlueprintType, Blueprintable)
struct FDialogueDataValues
{
    GENERATED_USTRUCT_BODY()

public:

    UPROPERTY(BlueprintReadWrite, VisibleAnywhere)
    TMap<FName, int32> Integers;

    UPROPERTY(BlueprintReadWrite, VisibleAnywhere)
    TMap<FName, int32> Floats;

    UPROPERTY(BlueprintReadWrite, VisibleAnywhere)
    TMap<FName, FName> Names;

    UPROPERTY(BlueprintReadWrite, VisibleAnywhere)
    TSet<FName> TrueBools;
};
```

# Inherit and implement `IDlgDialogueParticipant` interface

At the top of your `Character` class **.h file** add:
```cpp
// This file contains the FDialogueDataValues struct we created above
#include "ExampleDialogueData.h"

// To use IDlgDialogueParticipant
#include "DlgDialogueParticipant.h"
```

Inherit `IDlgDialogueParticipant`:
```cpp
class AExampleCharacter : public ACharacter, public IDlgDialogueParticipant
```

