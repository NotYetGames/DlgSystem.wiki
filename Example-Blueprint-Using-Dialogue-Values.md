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
