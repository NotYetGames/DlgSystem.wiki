# Check
1. Check `IDlgParticipant.h`. Your characters and npc-s have to implement it.
2. Check `DlgManager.h`. You will be able to start a dialogue using the static functionality there.
3. Check `DlgContext.h`. You will use a context instance to control the dialogue.
4. Check `DlgMemory.h`. You might need to serialize the HistoryMap member variable.

# Modules dependency
```mermaid
graph TD;
    A[DlgSystemEditor]-->B[UnrealEd];
    A-->C[DlgSystem];
    C-. WITH_EDITOR .->B;
    C-. WITH_EDITOR using IDlgDialogueEditorModule .->A
```

