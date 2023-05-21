- [ℹ️ NOTE: An example like here is implemented in the Example Project](#ℹ️-note-an-example-like-here-is-implemented-in-the-example-project)
- [1. Ensure your Character implements the `DlgDialogueParticipant` interface](#1-ensure-your-character-implements-the-dlgdialogueparticipant-interface)
- [2. Create a Blueprint Struct](#2-create-a-blueprint-struct)
  - [Copy the Struct from the Plugin Content](#copy-the-struct-from-the-plugin-content)
  - [Create New Struct](#create-new-struct)
- [3. Implement Participant Interface Functions](#3-implement-participant-interface-functions)
  - [Add a new variable with the name `DialogueDataStruct`, set the type to `DlgDataStruct` (or whatever your struct name is)](#add-a-new-variable-with-the-name-dialoguedatastruct-set-the-type-to-dlgdatastruct-or-whatever-your-struct-name-is)
  - [Implement `Get...` functions](#implement-get-functions)
  - [Implement `Modify...` functions](#implement-modify-functions)


## ℹ️ NOTE: An example like here is implemented in the [Example Project](https://github.com/NotYetGames/NotYetDlgSystemExample)

## 1. Ensure your Character implements the `DlgDialogueParticipant` interface

![Export_implement_interface_expanded](uploads/53b1a8b6cc3b12a465139f25709f1754/Export_implement_interface_expanded.png)

## 2. Create a Blueprint Struct

ℹ️  An example struct `Dlg_Data_Struct` you can copy is also in the [Example Project](https://github.com/NotYetGames/NotYetDlgSystemExample)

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

ℹ️  An example Blueprint `BP_ThirdPersonCharacter` you can copy/look at is also in the [Example Project](https://github.com/NotYetGames/NotYetDlgSystemExample)

### Add a new variable with the name `DialogueDataStruct`, set the type to `DlgDataStruct` (or whatever your struct name is)

![add_dialogue_struct_to_blueprint](uploads/c5df3cb95c362ffdcf041aebbfbfe4ff/add_dialogue_struct_to_blueprint.png)

### Implement `Get...` functions

![Export_ImplementBlueprint_Participant_GetFunctions](uploads/c12ab1e315e33fd80552de7f651e94ab/Export_ImplementBlueprint_Participant_GetFunctions.png)

### Implement `Modify...` functions

![Export_ImplementBlueprint_Participant_ModifyFunctions](uploads/8a385782088cf3013da4f7290e00924c/Export_ImplementBlueprint_Participant_ModifyFunctions.png)
