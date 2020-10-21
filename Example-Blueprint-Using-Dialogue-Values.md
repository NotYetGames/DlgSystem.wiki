# 3. Setting up the player character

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
