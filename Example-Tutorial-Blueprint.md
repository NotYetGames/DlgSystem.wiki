- [ℹ️ NOTE: 🏢 The FINAL Example Project is here](#ℹ️-note--the-final-example-project-is-here)
- [ℹ️ NOTE: 🎥 There is a video tutorial version here in this playlist](#ℹ️-note--there-is-a-video-tutorial-version-here-in-this-playlist)
- [1. Introduction](#1-introduction)
- [2. Getting started](#2-getting-started)
- [3. Setting up an NPC and a Dialogue](#3-setting-up-an-npc-and-a-dialogue)
  - [a. Create a new NPC `Blueprint`](#a-create-a-new-npc-blueprint)
  - [b. Implement the `GetParticipantName` **Functions**](#b-implement-the-getparticipantname-functions)
    - [GetParticipantName](#getparticipantname)
    - [GetParticipantDisplayName](#getparticipantdisplayname)
  - [c. Create \& Open `Dialogue`](#c-create--open-dialogue)
  - [d. Setup `Participant Name` and `Text` on first Node](#d-setup-participant-name-and-text-on-first-node)
  - [e. Setup first Node enter condition and create second Node](#e-setup-first-node-enter-condition-and-create-second-node)
  - [f. Setup Player Node and first End Node](#f-setup-player-node-and-first-end-node)
  - [g. Add Selector Node and the two Speech Nodes](#g-add-selector-node-and-the-two-speech-nodes)
  - [h. Add `ColorChangeRequestCount` Variable to the NPC **Blueprint**](#h-add-colorchangerequestcount-variable-to-the-npc-blueprint)
  - [i. Setup `ColorChangeRequestCount` Edge Condition](#i-setup-colorchangerequestcount-edge-condition)
  - [j. Setup `ColorChangeRequestCount` Node Enter Event](#j-setup-colorchangerequestcount-node-enter-event)
  - [k. Setup Final End Nodes](#k-setup-final-end-nodes)
  - [l. Make Cube NPC **Blueprint** change his Color](#l-make-cube-npc-blueprint-change-his-color)
    - [SetCubeColor](#setcubecolor)
    - [OnDialogueEvent](#ondialogueevent)
- [4. Setting up the Player](#4-setting-up-the-player)
  - [a. Implement the `DlgDialogueParticipant` Interface \& Required **Functions**](#a-implement-the-dlgdialogueparticipant-interface--required-functions)
    - [GetParticipantName](#getparticipantname-1)
    - [GetParticipantDisplayName](#getparticipantdisplayname-1)
  - [b. Create the `StartDialogueWithNPC` Custom Event](#b-create-the-startdialoguewithnpc-custom-event)
  - [c. Create the `SelectDialogueOption` Custom Event](#c-create-the-selectdialogueoption-custom-event)
- [5. Starting the **Dialogue**](#5-starting-the-dialogue)
  - [a. Setup Collision on the NPC **Blueprint**](#a-setup-collision-on-the-npc-blueprint)
  - [b. Setup Overlap Event with Player on the NPC **Blueprint**](#b-setup-overlap-event-with-player-on-the-npc-blueprint)
- [6. UI](#6-ui)
  - [a. Create the `UI_DialogueOption` Button Widget](#a-create-the-ui_dialogueoption-button-widget)
  - [b. Setup the `UI_DialogueOption` Button Widget](#b-setup-the-ui_dialogueoption-button-widget)
    - [Button Events](#button-events)
    - [Update](#update)
  - [c. Create the `UI_Dialogue` Widget](#c-create-the-ui_dialogue-widget)
  - [d. Setup the `UI_Dialogue` Widget](#d-setup-the-ui_dialogue-widget)
    - [Close \& Event Construct](#close--event-construct)
    - [Update](#update-1)
    - [Open](#open)
  - [e. Create the `UI_Dialogue` Widget on Begin Play](#e-create-the-ui_dialogue-widget-on-begin-play)
  - [f. Setup UI in `StartDialogueWithNPC` of the Player **Blueprint**](#f-setup-ui-in-startdialoguewithnpc-of-the-player-blueprint)
  - [g. Setup UI in `SelectDialogueOption` of the Player **Blueprint**](#g-setup-ui-in-selectdialogueoption-of-the-player-blueprint)
- [7. Start](#7-start)
- [8. Other](#8-other)
  - [a. Register Console Commands \& Clear History](#a-register-console-commands--clear-history)


# ℹ️ NOTE: 🏢 The FINAL [Example Project is here](https://github.com/NotYetGames/NotYetDlgSystemExample)
# ℹ️ NOTE: 🎥 There is a video tutorial version [here in this playlist](https://bit.ly/DlgSystemVideoTutorials)

# 1. Introduction

The purpose of this tutorial is to teach you how to use the dialogue system and how to integrate it into your own project.

The tutorial starts from the **Third Person template project**.

At the end the player character will be able to talk to our NPC, Mr. Cube and ask him to change his color. Mr. Cube will be happy to do that at the first few times, then he gets annoyed and won't change his color anymore.

# 2. Getting started

- Create new project using the **Third Person Blueprint template project** with the name DlgExample.
- Install plugin from marketplace / Get the plugin source from our repository ([Click HERE](/Getting-Started))

# 3. Setting up an NPC and a Dialogue

## a. Create a new NPC `Blueprint`

- Create a new **Blueprint** based on `Actor` with the name `BP_MrCube`.
- Open the **Blueprint**, add a `Cube` component.
- Go the the `Class Settings` to add the `DlgDialogueParticipant` interface to the implemented interfaces list.

![Export_SetupMrCube](uploads/a0ea51b24f2357dc877ec95b5a85b5d0/Export_SetupMrCube.png)

## b. Implement the `GetParticipantName` **Functions**

### GetParticipantName

- Open the `GetParticipantName` **Function**
- Create a `DialogueParticipantName` **Variable** of `Type` equal to `Name` on the **Blueprint** and set the value to `MrCube`.

![Export_SetupMrCube_GetParticipantName](uploads/62971fc850851f1e08115eb6d19d0ef7/Export_SetupMrCube_GetParticipantName.png)

### GetParticipantDisplayName

**NOTE: Only Used in the UI**

- Open the `GetParticipantDisplayName` **Function**
- Create a `DialogueParticipantDisplayName` **Variable** of `Type` equal to `Text` on the **Blueprint** and set the value to `Mr. Cube`.

![Export_SetupMrCube_GetParticipantDisplayName](uploads/8ab813291ed7313d2589201583aaf186/Export_SetupMrCube_GetParticipantDisplayName.png)

## c. Create & Open `Dialogue`

- Switch to the **Content Browser**
- Create a **Dialogue** asset with the name `Dlg_MrCube`
- Open the **Dialogue**
- Drag an edge from the border of the start node and place a `Speech node`.

![Export_CreateDialogue](uploads/26299fdef2c2c67c736e3f3bfaaad61e/Export_CreateDialogue.png)

## d. Setup `Participant Name` and `Text` on first Node

- With the recently added node selected, set the `Participant Name` to `MrCube`
- Set the `Text` to `I am Mr. Cube! What can I do for you?`

![Export_SetupMrCube_Dialogue_FirstNode](uploads/035ddddbe61816ec0593b3d20eb5efb0/Export_SetupMrCube_Dialogue_FirstNode.png)

## e. Setup first Node enter condition and create second Node

- Create a new `Speech node` and place it on the right of our first Node.
    - Set the `Participant Name` to `MrCube`
    - Set the `Text` to `Good to See you again!`
- Save the **Dialogue**
- Select the first Node you added
     - Add an `Enter Condition`
     - Set the `Condition Type` to `Was node already visited?`
     - The node index has to match the white number on the top right corner of the selected node
     - Make sure that the `Is Node Visited?` checkbox is unchecked

This setup will make sure that `MrCube` will say his name only the first time the player talks to him.

**Observe** the fact that the node has an icon on its top left corner - that means that it has an `Enter Condition`.

![Export_SetupMrCube_Dialogue_EnterCondition_FirstNode](uploads/6c49fa5d318f4f44f2a9e17a60102ad3/Export_SetupMrCube_Dialogue_EnterCondition_FirstNode.png)

## f. Setup Player Node and first End Node

- Add a `Speech Node` child from `Node 0`
    - Set the `Participant Name` to `Player`
    - Set the `Text` to `Could you change your color?`
- Add a `End Node` child from `Node 0`
- Make and edge from `Node 1` to the newly created Nodes: `Node 2` and `Node 3`
- On the edges leading to `Node 2` set the `Text` to `Ask him to change his color`
- On the edges leading to `Node 3` set the `Text` to `Leave`

![Export_SetupMrCube_Dialogue_SetupPlayerNode_And_FirstEndNode](uploads/ea86f9b677002f030475522468ad6845/Export_SetupMrCube_Dialogue_SetupPlayerNode_And_FirstEndNode.png)

## g. Add Selector Node and the two Speech Nodes

- Add a `Selector Node` child from Node 2
    - Set the `Participant Name` to `MrCube`
    - Set the `Selector Type` to `First`
- Add a `Speech Node` child from the `Selector Node` (`Node 4`)
    - Set the `Participant Name` to `MrCube`
    - Set the `Text` to `Sure. What color would you like to see?`
- Add a `Speech Node` child from the `Selector Node` (`Node 4`)
    - Set the `Participant Name` to `MrCube`
    - Set the `Text` to `I can't keep changing my color all the time! Just leave me alone!`

**This selector node automatically select the first child with satisfied conditions.**

![SetupMrCube_Dialogue_SelectorNode](uploads/30ae72630e780935268d0c5ab91a1568/SetupMrCube_Dialogue_SelectorNode.png)

## h. Add `ColorChangeRequestCount` Variable to the NPC **Blueprint**

- Open the `MrCube` NPC **Blueprint**
- Add a new `Variable` named `ColorChangeRequestCount`
- Set the `Type` to `Integer`
- Compile & Save the **Blueprint**

![SetupMrCube_ColorChangeRequestCount](uploads/b25abe9fc576ee3757effea12ac2e831/SetupMrCube_ColorChangeRequestCount.png)

## i. Setup `ColorChangeRequestCount` Edge Condition

- Select the Edge from `Node 4` to `Node 5`
    - Add a new `Condition`
    - Set the `Condition Type` to `Check Class Int Variable`
    - Set the `Participant Name` to `MrCube`
    - Set the `Variable Name` to `ColorChangeRequestCount`
    - Set the `Operation` to `<= (Is Less Than or Equal To)`
    - Set the `Int Value` to `3`

This will check the `ColorChangeRequestCount` variable (you will have to type it the first time you use it).

If it is less than or equal to `3` then `Mr. Cube` will be happy to change his color.

This selector node automatically select the first child with satisfied conditions - so each time the player asks `Mr. Cube` to change its color it will either say the text of `Node 5` or `Node 6` depending on the variable value.

This `ColorChangeRequestCount` variable will be Modified by the **Dialogue** in the next step.

![SetupMrCube_Dialogue_EdgeCondition_From_SelectorNode](uploads/43d10d08e6fac3ebde14e14504a9a17d/SetupMrCube_Dialogue_EdgeCondition_From_SelectorNode.png)

## j. Setup `ColorChangeRequestCount` Node Enter Event

- Select the `Speech Node 5`
    - Add a new `Enter Event`
    - Set the `Event Type` to `Modify Class Int Variable`
    - Set the `Participant Name` to `MrCube`
    - Set the `Variable Name` to `ColorChangeRequestCount`
    - Set the `Int Value` to 1
    - Make sure that the `Delta` checkbox is checked

This will increase the `ColorChangeRequestCount` variable each time the dialogue enters this node.

![Export_SetupMrCube_Dialogue_NodeEnterCondition_From_SelectorNode](uploads/75b7b6132dfbc56c4149a265538ee055/Export_SetupMrCube_Dialogue_NodeEnterCondition_From_SelectorNode.png)

## k. Setup Final End Nodes

- Add an `End Node` child from the `Speech Node 6`
- Add **three** `End Node` children from `Speech Node 5`
    - Set the Edge `Text` in this order from left to right: `Red`, `Green`, `Blue`
    - Add an `Enter Event` to all three Nodes
        - The `Participant Name` should be `MrCube`
        - The `Event Type` should be `Event`
    - Set the `Event Name` in this order from left to right: `ColorToRed`, `ColorToGreen`, `ColorToBlue`

![SetupMrCube_Dialogue_EndNodes_With_Event](uploads/6616e3afc89fd5a18acd3b71d4586da6/SetupMrCube_Dialogue_EndNodes_With_Event.png)

## l. Make Cube NPC **Blueprint** change his Color

- Open the `BP_MrCube` **Blueprint**

### SetCubeColor

- Create a new **Function** with the Name `SetCubeColor`
     - Add a new Parameter named `Color` of type `Vector`
     - Call `SetVectorParameterValueOnMaterials` on the Cube with the `Color` input
         - Set the `Parameter Name` to `Color`

![Export_SetupMrCube_SetCubeColor](uploads/f562b4898449d03f71897a1629ed070a/Export_SetupMrCube_SetCubeColor.png)

- Create a New **Material** like in the picture below and set it on the `Cube` Component of the `BP_MrCube` **Blueprint**

![Material_MrCube](uploads/e54f375848134afca641e486cdb9eb09/Material_MrCube.png)

### OnDialogueEvent

- In the `BP_MrCube` **Blueprint** open the `OnDialogueEvent` **Function**
- Place the `Switch on Relevant Dialogue Event` node - it lists the event names associated with Mr. Cube and works as a normal switch node.

![Export_SetupMrCube_SwitchOnRelevantDialogueEvent](uploads/e11ff6f19e6b1429f0494c89fe8339ba/Export_SetupMrCube_SwitchOnRelevantDialogueEvent.png)

- Call `SetCubeColor` depending on Event Name

![SetupMrCube_OnDialogueEvent](uploads/19d6839f28be7279b312eaae67701a8f/SetupMrCube_OnDialogueEvent.png)

# 4. Setting up the Player

## a. Implement the `DlgDialogueParticipant` Interface & Required **Functions**

- Open the Player **Blueprint** (for example `BP_ThirdPersonCharacter`)
- Go the the `Class Settings` to add the `DlgDialogueParticipant` interface to the implemented interfaces list.
- Add the `DialogueContext` **Variable** of `Type` equal to `DlgContext`

### GetParticipantName

- Open the `GetParticipantName` **Function**
- Add the `DialogueParticipantName` **Variable** of type `Name` and set the value to `Player`

![Export_SetupPlayer_GetParticipantName](uploads/faaf9776c93e99ef8b5550c4d513f237/Export_SetupPlayer_GetParticipantName.png)

### GetParticipantDisplayName

**NOTE: Only Used in the UI**

- Open the `GetParticipantDisplayName` **Function**
- Add the `DialogueParticipantDisplayName` **Variable** of type `Text` and set the value to `Player` (or whatever you want)

![Export_SetupPlayer_GetParticipantDisplayName](uploads/51a3d7175e5e255991626368a3c69ad0/Export_SetupPlayer_GetParticipantDisplayName.png)

## b. Create the `StartDialogueWithNPC` Custom Event

- Open the `EventGraph` of your Player **Blueprint**
- Add a `Custom Event` with the Name `StartDialogueWithNPC`
- Set the following inputs
    - `Dialogue` of type `DlgDialogue`
    - `NPC` of type `Object`
- Start the Dialogue by calling `StartDialogue`
- Use the return value of the `StartDialogue` to set the `DialogueContext` **Variable** of the **Blueprint**

![Blueprint_AddCustomEvent](uploads/edf6e5d95c3f43a369bbc89b2eb56929/Blueprint_AddCustomEvent.png)

![SetupPlayer_StartDialogueWithNPC_Partial](uploads/e5d5c25e7ee500fd701a515fa85732e7/SetupPlayer_StartDialogueWithNPC_Partial.png)

## c. Create the `SelectDialogueOption` Custom Event

- Open the `EventGraph` of your Player **Blueprint**
- Add a `Custom Event` with the Name `SelectDialogueOption`
- Set the following inputs
    - `OptionIndex` of type `Integer`
- Call `ChooseOption` (NOTE: we will handle the return value later when we have the UI setup)

![SetupPlayer_SelectDialogueOption_Partial](uploads/74cb79a39c40183999f463abb56f514d/SetupPlayer_SelectDialogueOption_Partial.png)

# 5. Starting the **Dialogue**

## a. Setup Collision on the NPC **Blueprint**

- Open the `BP_MrCube` **Blueprint**
- Add a `Sphere Collision` **Component** as a child of the `Cube` **Component**
    - Set  the `Sphere Radius` to `300.0`

![Export_SetupMrCube_SphereCollision](uploads/845073e45752be3094e02d7f94c05d8a/Export_SetupMrCube_SphereCollision.png)

## b. Setup Overlap Event with Player on the NPC **Blueprint**

- Open the `EventGraph` on the `BP_MrCube` **Blueprint**
- Add a **Variable** with the Name `Dialogue` of Type `DlgDialogue`
    - Set the value to `Dlg_MrCube`
- Add a `On Component Being Overlap` on the `Sphere Collision` Component you added in [step a](#a-setup-collision-on-the-npc-blueprint).
- Cast the `Other Actor` to your Player **Blueprint** and call `StartDialogueWithNPC` (created [here](#b-create-the-startdialoguewithnpc-custom-event))

![Export_SetupMrCube_SphereCollision_OnComponentBeginOverlap](uploads/0ce07fa24cd88f6a481138fd8d363861/Export_SetupMrCube_SphereCollision_OnComponentBeginOverlap.png)

# 6. UI

The UI will be composed from two widgets
- `UI_DialogueOption` - Which is just a button with a text, this represents a dialogue option
- `UI_Dialogue` - Which is the main UI widget that contains `Text`, `Participant Name` and the multiple ``UI_DialogueOption` options

ℹ️  Example widgets `UI_DialogueOption` and `UI_Dialogue` you can copy/look at are in the [Example Project](https://github.com/NotYetGames/NotYetDlgSystemExample)

## a. Create the `UI_DialogueOption` Button Widget

- Switch to the **Content Browser**
- Create a new **Widget Blueprint** with the name `UI_DialogueOption`
- Open the `UI_DialogueOption` **Widget Blueperint**
- Add a `Button Widget`  with the name `ButtonX`
    - Set it as the root of the widget
- Add a `TextBlock Widget` as a child of the Button, with the name `OptionText`
- Make them both as `Variables`

![Export_Setup_UI_DialogueOption](uploads/397dffe88b9a813cde87946db3dc954c/Export_Setup_UI_DialogueOption.png)

## b. Setup the `UI_DialogueOption` Button Widget

- Switch to the `Graph` of the  `UI_DialogueOption` **Widget Blueperint**
- Add a new **Variable** of `Type` equal to `Integer` and `Name` equal to  `OptionIndex`
- Compile & Save the **Blueprint**

### Button Events

- Select the `ButtonX` Button and add the following three events: `On Clicked`, `On Hovered`, `On Unhovered`
- From the `On Clicked` call `SelectDialogueOption` (created [here](#c-create-the-selectdialogueoption-custom-event)) on your Player **Blueprint**
- From the `On Hovered` events set the color of your `OptionText`

![Export_Setup_UI_DialogueOption_ButtonX_Events](uploads/ad66a6a7913e35c49320fc1150694992/Export_Setup_UI_DialogueOption_ButtonX_Events.png)

### Update

- Add a Custom Event with the Name `Update`

![Blueprint_AddCustomEvent](uploads/edf6e5d95c3f43a369bbc89b2eb56929/Blueprint_AddCustomEvent.png)

- Add as input a **Parameter** with the `Name` equal to `Context` and `Type` equal to `DlgContext`
- Update the `OptionText` only if the `OptionIndex` is Valid and set the widget visibility in each case

![Export_Setup_UI_DialogueOption_Update](uploads/3c73d4e67dd4e1f01fc7ad0090d52db8/Export_Setup_UI_DialogueOption_Update.png)

## c. Create the `UI_Dialogue` Widget

- Switch to the **Content Browser**
- Create a new **Widget Blueprint** with the name `UI_Dialogue`
- Open the `UI_Dialogue` **Widget Blueperint**
- Set a `Canvas Panel Widget` as the root
- Add the following `TextBlock Widgets`: `SpeakerName` and `Text`
- Add a `VerticalBox Widget` with the Name equal to `Options`
    - Add four `UI_DialogueOption Widgets` inside this vertical box
    - Set the `Option Index` for each of them
- All these Widgets should be `Variables`
- All the `Variables` are anchored to the bottom left

![Export_Setup_UI_Dialogue](uploads/455e6f7761d7ac7034c2977ccf392a0f/Export_Setup_UI_Dialogue.png)

## d. Setup the `UI_Dialogue` Widget

- Switch to the `Graph` of the  `UI_Dialogue` **Widget Blueperint**

### Close & Event Construct

- On `Event Construct` hide this Widget
- Add a Custom Event with the Name `Close`
    - Which hides this Widget
    - And sets the Input Mode and Hides the Mouse

![Setup_UI_Dialogue_EventConstruct_and_Close](uploads/7e8351beb8a343b3a30670d59ce429b6/Setup_UI_Dialogue_EventConstruct_and_Close.png)

### Update

- Add a Custom Event with the Name `Update`
- Set the `SpeakerName`, `Text` and `Avatar` (Optional)
- Iterate over all the `UI_DialogueOption Widgets` and call `Update` (created [here](#b-setup-the-ui_dialogueoption-button-widget)) on them

![Setup_UI_Dialogue_Update](uploads/0d35990cddc55d255096c99d1ac69bd1/Setup_UI_Dialogue_Update.png)

### Open

- Add a Custom Event with the Name `Open`
- Set this Widget to `Visible`
- Set the Input Mode and Show the Mouse
- Call the `Update` event on this Widget you created previously

![Setup_UI_Dialogue_Open](uploads/a7486fe45e7bbedb8c5b833628dd1873/Setup_UI_Dialogue_Open.png)

## e. Create the `UI_Dialogue` Widget on Begin Play

- Open the Player **Blueprint** (for example `BP_ThirdPersonCharacter`)
- Create a `UI_Dialogue` **Variable** of `Type` equal to `UI_Dialogue` (This is the Dialogue Widget you created above)
- Open the `EventGraph` and on `Event BeginPlay` Create the new widget and add it to viewport

![Export_SetupPlayer_BeginPlay](uploads/eeb24de33903b7d763ccf56c48b5e233/Export_SetupPlayer_BeginPlay.png)

## f. Setup UI in `StartDialogueWithNPC` of the Player **Blueprint**

- Go to the [`StartDialogueWithNPC` Event you Created](#b-create-the-startdialoguewithnpc-custom-event)
- There at the end `Open` the `UI_Dialogue`

![SetupPlayer_StartDialogueWithNPC](uploads/9ad68f39f973d2012ed97c006f42c146/SetupPlayer_StartDialogueWithNPC.png)

## g. Setup UI in `SelectDialogueOption` of the Player **Blueprint**

- Go to the [`SelectDialogueOption` Event you Created](#c-create-the-selectdialogueoption-custom-event)
- There at the end `Update` the `UI_Dialogue`
- And reset the `DialogueContext` and `Close` the `UI_Dialogue` if `ChooseOption` returns `false`

![SetupPlayer_SelectDialogueOption](uploads/6aa95b171bdfa48f8f900329757c7154/SetupPlayer_SelectDialogueOption.png)

# 7. Start

- Place the `BP_MrCube` **Blueprint** in the level
- If you start the game and go near him the dialogue should start
- You can ask him to change his color four times before he gets annoyed
- Leaving him and returning again triggers the dialogue again

![PlayingGame](uploads/a7c46d507c3f4734ace8f14c2f7746b4/PlayingGame.png)


# 8. Other

## a. Register Console Commands & Clear History

- Open your `GameMode` **Blueprint** (for example `BP_ThirdPersonGameMode`)
- On `Event Begin Play` call `Register Dialogue Console Commands` and `Clear Dialogue History
- On `Event End Play` call `Unregister Dialogue Console Commands`

![SetupGameMode_BeginPlay_and_EndPlay](uploads/f3ea76a0c81a619fa87d92a5aa9c056f/SetupGameMode_BeginPlay_and_EndPlay.png)
