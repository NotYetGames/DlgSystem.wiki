[[_TOC_]]

## Getting started
1. Create new project using the Top-Down C++ template with the name DlgExample
2. Install plugin from marketplace / Get the plugin source from our repository

## Setting up the player character using C++

1. Add the DlgSystem plugin as a dependency to the `DlgExample.Build.cs` file:
    ```c
    public DlgExample(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "HeadMountedDisplay" });

        // Plugins
        PrivateDependencyModuleNames.AddRange(new string[] { "DlgSystem" });
    }
    ```

2. Add a new header to the project with the name `DlgExampleDialogueData.h`. It will contain a struct with a few containers - those can store the variables associated with this character used for conditions in the dialogues.

    ```c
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
    ```c
    #include "DlgExampleDialogueData.h"
    #include "DlgDialogueParticipant.h"
    ```
4. The character class has to implement the interface:
    ```c
    class ADlgExampleCharacter : public ACharacter, public IDlgDialogueParticipant
    ```

5. Still inside `ADlgExampleCharacter` create a variable with the struct we defined earlier and a few others. The `DlgParticipantName` is an obligatory variable - the dialogues will reference the character using this. `DlgParticipantDisplayName` and `DlgParticipantIcon` can be used in the UI.

    ```C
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
    ```C
    /** Dialogue System interface */

	FName GetParticipantName_Implementation() const override { return DlgParticipantName; }
	FText GetParticipantDisplayName_Implementation(FName ActiveSpeaker) const override { return DlgParticipantDisplayName; }
	UTexture2D* GetParticipantIcon_Implementation(FName ActiveSpeaker) const override { return DlgParticipantIcon; }

	bool ModifyIntValue_Implementation(const FName& ValueName, bool bDelta, int32 Value) override;
	bool ModifyFloatValue_Implementation(const FName& ValueName, bool bDelta, float Value) override;
	bool ModifyBoolValue_Implementation(const FName& ValueName, bool bValue) override;
	bool ModifyNameValue_Implementation(const FName& ValueName, const FName& NameValue) override;

	float GetFloatValue_Implementation(const FName& ValueName) const override;
	int32 GetIntValue_Implementation(const FName& ValueName) const override;
	bool GetBoolValue_Implementation(const FName& ValueName) const override;
	FName GetNameValue_Implementation(const FName& ValueName) const override;

	bool OnDialogueEvent_Implementation(const FName& EventName) override { return false; }
	bool CheckCondition_Implementation(const FName& ConditionName) const override { return false; }
    ```
    Cpp:
    
    ```C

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


## Setting up the player character using Blueprint

1. Open the `TopDownCharacter` Blueprint. Add the `DlgDialogueParticipant` interface in the `Class Settings` panel.
![CharBP0](/uploads/3e060770d1e45f077e710eb020038697/CharBP0.PNG)

2. Open the newly added `GetParticipantName` interface function and create a `Name` variable called `ParticipantName`. The function should return it. Set the value to `MyCharacterName`.
![CharBP1](/uploads/acc007835a224da47b688cff4e9286b8/CharBP1.PNG)

3. Return to the content browser. Create a new Structure with the name `DlgData`. Add 4 variables (3 maps and a set):
![CharBP2](/uploads/41a59fa0fbba8114e98d693784c698ee/CharBP2.PNG)

4. Go back to the character blueprint. Add a new variable with the name `DlgData`, set the type to `DlgData`.

5. Implement the `Modify...` and `Get...` interface functions:
![CharBP3](/uploads/07561acd90a3479deec09ce6ab7f3b1f/CharBP3.PNG)
![CharBP4](/uploads/933a676387a9ede6e19b286b9b623a9d/CharBP4.PNG)
![CharBP5](/uploads/ceaa5fa6296052c8ff8da4921fbc447c/CharBP5.PNG)
![CharBP6](/uploads/5eaaa9ad3d74d0ca207fe50c941cd09c/CharBP6.PNG)
![CharBP7](/uploads/4c4c4f751ca29f77d3417a62e685ebe5/CharBP7.PNG)
![CharBP8](/uploads/5c668f9d5fdd8989e4f212d131f0a6a9/CharBP8.PNG)
![CharBP9](/uploads/b48070aaf11c26f124e509e2dafd03de/CharBP9.PNG)
![CharBP10](/uploads/e4b496b0202b03bdbe15ec7441bb8ede/CharBP10.PNG)


## Setting up an NPC using Blueprint

## Creating a Dialogue between the player and the NPC

## UI and Dialogue control