[[_TOC_]]

# 1. Introduction

The purpose of this tutorial is to teach you how to use the dialogue system and how to integrate it into your own project.

You can find the **C++** version of the final project in its repository [here](https://gitlab.com/NotYetGames/DlgSystemExample) (select the branch for your UE version). 


The tutorial starts from the Top-Down template project. At the end the player character will be able to talk to our NPC Mr. Cube and ask him to change his color. Mr. Cube will be happy to do that at the first few times, then he gets annoyed and won't change his color anymore.


# 2. Getting started

1. Create new project using the Top-Down C++ template with the name DlgExample.

2. Install plugin from marketplace / Get the plugin source from our repository.

# 3. Setting up the player character

1. Add the DlgSystem plugin as a dependency to the `DlgExample.Build.cs` file:
```cpp
public DlgExample(ReadOnlyTargetRules Target) : base(Target)
{
    PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
    PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "HeadMountedDisplay" });

    // Plugins
    PrivateDependencyModuleNames.AddRange(new string[] { "DlgSystem" });
}
```

2. Add a new header to the project with the name `DlgExampleDialogueData.h`. It will contain a struct with a few containers - those can store the variables associated with a participant used for conditions in the dialogues.
```cpp
#include "CoreMinimal.h"
#include "DlgExampleDialogueData.generated.h"

USTRUCT(BlueprintType, Blueprintable)
struct FDlgExampleDialogueData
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


3. Open the `DlgExampleCharacter.h` and add includes for the file we just created and for the header containing the `IDlgDialogueParticipant` interface:
```cpp
#include "DlgExampleDialogueData.h"
#include "DlgDialogueParticipant.h"
```

4. The character class has to implement the interface:
```cpp
class ADlgExampleCharacter : public ACharacter, public IDlgDialogueParticipant
```

5. Still inside `ADlgExampleCharacter` create a variable with the struct we defined earlier and a few others. The `DlgParticipantName` is an obligatory variable - the dialogues will reference the character using this. `DlgParticipantDisplayName` and `DlgParticipantIcon` can be used in the UI.
```cpp
UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = DlgData, meta = (AllowPrivateAccess = "true"))
FDlgExampleDialogueData DlgData;

UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = DlgData, meta = (AllowPrivateAccess = "true"))
FName DlgParticipantName = FName("MyCharacterName");

UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = DlgData, meta = (AllowPrivateAccess = "true"))
FText DlgParticipantDisplayName;

UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = DlgData, meta = (AllowPrivateAccess = "true"))
UTexture2D* DlgParticipantIcon;
```

6. Override the interface functions. Most of them just modifies the data inside the struct we created earlier. `OnDialogueEvent_Implementation` and `CheckCondition_Implementation` have no implementation here: it is highly recommended to define those in blueprint using the helper node which gathers the possible FName values from the dialogues.

Header:
```cpp
/** Dialogue System interface */

FName GetParticipantName_Implementation() const override { return DlgParticipantName; }
ETextGender GetParticipantGender_Implementation() const override { return ETextGender::Neuter; }
FText GetParticipantDisplayName_Implementation(FName ActiveSpeaker) const override { return DlgParticipantDisplayName; }
UTexture2D* GetParticipantIcon_Implementation(FName ActiveSpeaker, FName ActiveSpeakerState) const override { return DlgParticipantIcon; }

bool ModifyIntValue_Implementation(FName ValueName, bool bDelta, int32 Value) override;
bool ModifyFloatValue_Implementation(FName ValueName, bool bDelta, float Value) override;
bool ModifyBoolValue_Implementation(FName ValueName, bool bValue) override;
bool ModifyNameValue_Implementation(FName ValueName, FName NameValue) override;

float GetFloatValue_Implementation(FName ValueName) const override;
int32 GetIntValue_Implementation(FName ValueName) const override;
bool GetBoolValue_Implementation(FName ValueName) const override;
FName GetNameValue_Implementation(FName ValueName) const override;

bool OnDialogueEvent_Implementation(FName EventName) override { return false; }
bool CheckCondition_Implementation(FName ConditionName) const override { return false; }
```

CPP:
```cpp
bool ADlgExampleCharacter::ModifyIntValue_Implementation(const FName& ValueName, bool bDelta, int32 Value)
{
    if (!DlgData.Integers.Contains(ValueName))
        DlgData.Integers.Add(ValueName, 0);

    if (bDelta)
        DlgData.Integers[ValueName] += Value;
    else
        DlgData.Integers[ValueName] = Value;

    return true;
}

bool ADlgExampleCharacter::ModifyFloatValue_Implementation(const FName& ValueName, bool bDelta, float Value)
{
    if (!DlgData.Floats.Contains(ValueName))
        DlgData.Floats.Add(ValueName, 0.0f);

    if (bDelta)
        DlgData.Floats[ValueName] += Value;
    else
        DlgData.Floats[ValueName] = Value;

    return true;
}

bool ADlgExampleCharacter::ModifyBoolValue_Implementation(const FName& ValueName, bool bValue)
{
    if (bValue)
        DlgData.TrueBools.Add(ValueName);
    else
        DlgData.TrueBools.Remove(ValueName);

    return true;
}

bool ADlgExampleCharacter::ModifyNameValue_Implementation(const FName& ValueName, const FName& NameValue)
{
    if (DlgData.Names.Contains(ValueName))
        DlgData.Names[ValueName] = NameValue;
    else
        DlgData.Names.Add(ValueName, NameValue);

    return true;
}


float ADlgExampleCharacter::GetFloatValue_Implementation(const FName& ValueName) const
{
    return DlgData.Floats.Contains(ValueName) ? DlgData.Floats[ValueName] : 0.0f;
}

int32 ADlgExampleCharacter::GetIntValue_Implementation(const FName& ValueName) const
{
    return DlgData.Integers.Contains(ValueName) ? DlgData.Integers[ValueName] : 0;
}

bool ADlgExampleCharacter::GetBoolValue_Implementation(const FName& ValueName) const
{
    return DlgData.TrueBools.Contains(ValueName);
}

FName ADlgExampleCharacter::GetNameValue_Implementation(const FName& ValueName) const
{
    return DlgData.Names.Contains(ValueName) ? DlgData.Names[ValueName] : NAME_None;
}
```

1. Open `DlgExamplePlayerController.h` and add the following property at the end of the class:
```cpp
protected:
    UPROPERTY(BlueprintReadOnly)
    UDlgContext* ActiveContext = nullptr;
```

2. Add the following public functions:

Header:

```cpp
UFUNCTION(BlueprintCallable, Category = DlgSystem)
void StartDialogue(UDlgDialogue* Dialogue, UObject* OtherParticipant);

UFUNCTION(BlueprintCallable, Category = DlgSystem)
void SelectDialogueOption(int32 Index);
```

CPP:

```cpp
#include "DlgContext.h"
#include "DlgManager.h"

// ...

void ADlgExamplePlayerController::StartDialogue(class UDlgDialogue* Dialogue, UObject* OtherParticipant)
{
    ActiveContext = UDlgManager::StartDialogue2(Dialogue, GetPawn(), OtherParticipant);
}

void ADlgExamplePlayerController::SelectDialogueOption(int32 Index)
{
    if (ActiveContext == nullptr || Index < 0 || Index >= ActiveContext->GetOptionNum())
    return;

    if (!ActiveContext->ChooseChild(Index))
    ActiveContext = nullptr;
}
```

