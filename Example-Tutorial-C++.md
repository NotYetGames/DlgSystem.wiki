[[_TOC_]]

[[_TOC_]]

# 1. Introduction

The purpose of this tutorial is to teach you how to use the dialogue system and how to integrate it into your own project.

> **DISCLAIMER**: the result of this tutorial is not something you should consider a good starting point to build your own game on. I tried to keep everything as simple as possible (which lead to poor design choices).

Some parts of the tutorial have **a)** and **b)** variations: follow **a)** if you are okay with **C++** and follow **b)** if you are a **Blueprint** only person.

You can find the **C++** version of the final project in its repository [here](https://gitlab.com/NotYetGames/DlgSystemExample) (select the branch for your UE version). 


The tutorial starts from the Top-Down template project. At the end the player character will be able to talk to our NPC Mr. Cube and ask him to change his color. Mr. Cube will be happy to do that at the first few times, then he gets annoyed and won't change his color anymore.


# 2. Getting started

1. Create new project using the Top-Down C++ template with the name DlgExample.

2. Install plugin from marketplace / Get the plugin source from our repository (TODO)

# 3. Setting up the player character

## a) C++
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
    Cpp:
    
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


## b) Blueprint

1. Open the `TopDownCharacter` Blueprint. Add the `DlgDialogueParticipant` interface in the `Class Settings` panel.
![CharBP0](/uploads/3e060770d1e45f077e710eb020038697/CharBP0.PNG)

2. Open the newly added `GetParticipantName` interface function and create a `Name` variable called `ParticipantName`. The function should return it. Set the value to `MyCharacterName`.
![CharBP1](/uploads/acc007835a224da47b688cff4e9286b8/CharBP1.PNG)

3. Return to the content browser. Create a new Structure with the name `DlgData`. Add 4 variables (3 maps and a set):
![CharBP2](/uploads/41a59fa0fbba8114e98d693784c698ee/CharBP2.PNG)

4. Go back to the character blueprint. Add a new variable with the name `DlgData`, set the type to `DlgData`.

5. Implement the `Modify...` and `Get...` interface functions:
![function_ModifyNameValue](uploads/f6e818e81f988ce149a0b39dae4163e2/function_ModifyNameValue.png)
![function_ModifyIntValue](uploads/27f27ba0ff30582d1c0b2d3bc0ebbd06/function_ModifyIntValue.png)
![function_ModifyFloatValue](uploads/216eafaa00bc181623318467c03abd63/function_ModifyFloatValue.png)
![function_ModifyBoolValue](uploads/be78bc7fc11bb39e9cb38c5d0a8a3ace/function_ModifyBoolValue.png)

![function_GetNameValue](uploads/20db7b1410da8423d9e0eab58e566e3d/function_GetNameValue.png)
![function_GetIntValue](uploads/b922dbd29b37f3e732874bf49ab2e80a/function_GetIntValue.png)
![function_GetFloatValue](uploads/0b3d15778a9133eeff837906d555dd69/function_GetFloatValue.png)
![function_GetBoolValue](uploads/a8bd53d32051ead5f506c38a354ad5e4/function_GetBoolValue.png)

# 4. Setting up an NPC and a Dialogue

1. Create a new `Blueprint` based on `Actor` with the name `MrCube`. Open the blueprint, add a `Cube` component and set it as root component. Go the the Class Settings to add the `DlgDialogueParticipant` interface to the implemented interfaces list.
![Cube0](/uploads/57577a4fe73a42aaf750ac4bb704695d/Cube0.PNG)

2. Open the `GetParticipantName` function and create a `DlgName` variable. Set the value to `MrCube`.
![Cube1](/uploads/118fbe94689e4ee838d247b446dae59d/Cube1.PNG)

3. Switch to the content browser. Create a `Dialogue` asset with the name `DlgMrCube`
![Cube2](/uploads/22da155e5f62068382efe5c8efbfffea/Cube2.PNG)

4. Open the dialogue. Drag an edge from the border of the start node and place a `Speech node`.
![Cube3](/uploads/4744e6eec1f870795337ff3b400fb32a/Cube3.PNG)

5. With the newly added node selected set the `Participant Name` to `MrCube`, and the Text to "I am Mr. Cube! What can I do for you?" in the `details panel`.
![Cube4](/uploads/a675eea0a10c48357970a545c7490123/Cube4.PNG)
![Cube5](/uploads/e5d32821e9af669940db71c57f3d78af/Cube5.PNG)

6. Add a new node speech child to the `Start node` on the left. Set the owner and the text based on the image. Select the first node you added and add an enter condition. Set the `Condition Type` to `Was node already visited`. The node index has to match the white number on the top right corner of the selected node. Make sure that the `Is Node Visited?` checkbox is unchecked. This setup will make sure that MrCube will say his name only the first time the player talks to him. (Observe the fact that the node has an icon on its top right corner - that means that it has an event).
![Cube6](/uploads/99dfbdf4c9417381f67812bc94a4e870/Cube6.PNG)

7. Check the `Is Virtual Parent` checkbox for both Speech nodes. Checking it makes the nodes gray. Add a new `Speech node` and make it the child of both gray Speech nodes. This way both node will list the same edges as player choices - the ones going out from the last node you added. That node will never be reached and no need to add text to it.
![Cube7](/uploads/2d2baf236d98623c8a99efb544e1fe2f/Cube7.PNG)

8. Add an `End node` as the child of the `Speech node`, and set the text of the edge to `Leave`
![Cube8](/uploads/d58f2463a80368a144f4a6c96969e057/Cube8.PNG)

9. Setup a new `Speech node` and edge based on the image. The `ParticipantName` of the node should be `MyCharacterName`.
![Cube9](/uploads/4139af4533f44240030ce77c89c9e89a/Cube9.PNG)

10. Add the `Selector node` (the aqua one in the image), the two Speech nodes and the End node and place the edges based on the image. Select the edge with the icon in it and add the condition. This will check the `ColorChangeRequest` variable (you will have to type it the first time you use it) of the player character. If it is less than or equal to 3 Mr. Cube will be happy to change his color. This selector node automatically select the first child with satisfied conditions - so each time the player asks Mr. Cube to change its color it will either say the text of Node 6 or Node 7 depending on the variable value. The value will be modified by the dialogue in step 12.
![Cube10](/uploads/3e13f70d269c297f9fc06a7ea264af3e/Cube10.PNG)

11. Add the three End nodes. Set the edge texts to `Red`, `Green` and `Blue` from left to right. Add an enter event to the three end nodes. The Participant Name and the Event Type should be the same. Set the `Event Name` to `ColorToRed`, `ColorToGreen`, `ColorToBlue` from left to right.
![Cube11](/uploads/b4bcf10083752aa8ec25f70d0a7acfcb/Cube11.PNG)

12. Select the Speech node where Mr. Cube asks for the color. Add an enter event and fill it based on the image. Make sure that the `Delta` checkbox is checked - this will increase the `ColorChangeRequest` variable each time the dialogue enters this node. Remember that if the player does not have an integer variable yet it is default initialized to 0 - you do not have to do anything else about this value.
![Cube12](/uploads/1da2e0d95f876ff7dac275b0554a67d3/Cube12.PNG)

13. Time to make Mr. Cube change his color. Save the Dialogue and go to the MrCube Blueprint. Open the OnDialogueEvent function. Place the `Switch on Relevant Dialogue Event` node - it lists the event names associated with Mr. Cube and works as a normal switch node.
![Cube13](/uploads/c7b9c68761505afd390da2f113af9f9b/Cube13.PNG)

14. Call the SetVectorParameterValueOnMaterial function based on the input event to change the `Color` parameter.
![Cube14](/uploads/1278ffb034e8166c4a9b79f306aaa1b8/Cube14.PNG)


## a) C++

1. Open `DlgExamplePlayerController.h` and add the following property at the end of the class:
```cpp
protected:
        UPROPERTY(BlueprintReadOnly)
        class UDlgContext* ActiveContext = nullptr;
```

2. Add the following public functions:

    Header:

    ```cpp
    UFUNCTION(BlueprintCallable, Category = DlgSystem)
    void StartDialogue(class UDlgDialogue* Dialogue, UObject* OtherParticipant);

    UFUNCTION(BlueprintCallable, Category = DlgSystem)
    void SelectDialogueOption(int32 Index);
    ```

    Cpp:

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

## b) Blueprint
1. Open the `TopDownController` Blueprint and add a `DlgContext` variable. Make it public.
![tc0](/uploads/c98ab9bb26f09bd8da3c794cb0e875a6/tc0.png)

2. Add the `StartDialogue` function. Input parameters are a `Dialogue` and an `Object`. Use the return value to set the ActiveContext variable.
![tc1](/uploads/0de3c09d2364a95cf4444e9287605464/tc1.png)

3. Add the `SelectDialogueOption`function.
![function_SelectDialogueOption](uploads/d48f54dc54f2693bb7bf9bb29fd20483/function_SelectDialogueOption.png)

# 5. Starting the dialogue
1. Open MrCube Blueprint and add a `DlgDialogue` variable. Set the default value to `DlgMrCube`.
2. Add a `SphereCollision Component`, and a Component Begin Overlap event.
3. Setup the event based on the image
![trigger0](/uploads/0e59a2f64fba6183bd33ce8e8314d8dc/trigger0.png)

# 6. UI
If you used blueprint only your PlayerCharacter and PlayerController have a different name then the ones used in the images of this section. Other than that everything should work fine - just use your own blueprints for those.

1. Create a new `User Widget` with the name `DlgWidget` and construct the setup based on the image. All the variable is anchored to the bottom left and all the texts are marked to be variables.
![ui0](/uploads/d480ce9a3bf3fd07dd1a13198edb803a/ui0.png)

2. Add the button pressed events.
![ui1](/uploads/d8d65be8fe8ab2cb9f1e05f65b00426a/ui1.png)

3. Create the `UpdateOption` function.
![ui2](/uploads/38cc4b1c8d4095fd33199947387b8bce/ui2.png)

4. Show/Hide and setup everything from tick:
![ui3](/uploads/0c6c28c16d66e42772a98f1abaf444eb/ui3.png)
![ui5](/uploads/5c3ce9f9e0fe7a8f3821c4ce2c8a2abc/ui5.png)

5. Create the widget and add to the viewport in the `BeginPlay` of the PlayerCharacter blueprint. If you worked with blueprint only your `BeginPlay` already contain some code. Adding the nodes from the image to the beginning of your Event BeginPlay works fine.
![ui6](/uploads/2b786a5ea52729512fb653c7b2c3cd8c/ui6.png)

Set the return value of the `GetDlgParticipantIcon` functions in both the character and the MrCube blueprint.

Place MrCube to the level. If you start the game and go near him the dialogue should start. You can ask him to change his color four times before he gets annoyed. (Leaving him and returning again triggers the dialogue again).