[[_TOC_]]

## ℹ️ NOTE: An example like here is implemented in the [Example Project](http://bit.ly/NYDlgSystemExample)

## 1. Ensure your Character implements the `DlgDialogueParticipant` interface

![implement_interface_with_annotations](uploads/547cebc52f3478ad9e24c5b86602fd2a/implement_interface_with_annotations.png)

![implement_interface_expanded_with_annotations](uploads/d91c3014185ba725a03c820d2651e1c3/implement_interface_expanded_with_annotations.png)

## 2. Create a Blueprint Struct

ℹ️  An example struct `Dlg_Data_Struct` you can copy is also in the [Example Project](http://bit.ly/NYDlgSystemExample)

### Copy the Struct from the Plugin Content

- In the content Browser Press **View Options** -> **Show Plugin Content**
- Navigate to the **DlgSystem Content**
- Copy the **Example_Struct_DialogueData** to your Project Content Folder

![Export_ExampleBlueprintStruct](uploads/b59bc09570f7061950838a160ee8e2d1/Export_ExampleBlueprintStruct.png)

### Create New Struct

- Create new asset from the content browser -> **Blueprints** -> **Structure**
- Add 4 new variables, make **Save Game** to be checked for all of them.
    - **Integers** - Map (Dictionary) from `Name` to `Integer`
    - **Floats** - Map (Dictionary) from `Name` to `Float`
    - **Names** - Map (Dictionary) from `Name` to `Name`
    - **TrueBools** - Set of `Name`

![Export_NewBlueprintStruct](uploads/7a3c8308698c51cf39771ccbdb342a2b/Export_NewBlueprintStruct.png)

## 3. Implement Participant Interface Functions

ℹ️  An example Blueprint `BP_ThirdPersonCharacter` you can copy/look at is also in the [Example Project](http://bit.ly/NYDlgSystemExample)

### Add a new variable with the name `DialogueDataStruct`, set the type to `DlgDataStruct` (or whatever your struct name is)

![add_dialogue_struct_to_blueprint](uploads/c5df3cb95c362ffdcf041aebbfbfe4ff/add_dialogue_struct_to_blueprint.png)

### Implement `Get...` functions

![Export_ImplementBlueprint_Participant_GetFunctions](uploads/c12ab1e315e33fd80552de7f651e94ab/Export_ImplementBlueprint_Participant_GetFunctions.png)

### Implement `Modify...` functions

![function_ModifyNameValue](uploads/f6e818e81f988ce149a0b39dae4163e2/function_ModifyNameValue.png)
![function_ModifyIntValue](uploads/27f27ba0ff30582d1c0b2d3bc0ebbd06/function_ModifyIntValue.png)
![function_ModifyFloatValue](uploads/216eafaa00bc181623318467c03abd63/function_ModifyFloatValue.png)
![function_ModifyBoolValue](uploads/be78bc7fc11bb39e9cb38c5d0a8a3ace/function_ModifyBoolValue.png)


