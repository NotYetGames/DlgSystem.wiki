The plugin contains a dialogue backend system with proper editor support for unreal engine. We tried to make it as general as possible, but the main design decisions were made based on the needs of our own game. The source code is public though - even if your needs are different you may find it a good starting point.

This document is describing both the integration and the usage of the system, however it expects some general knowledge about the engine from you.

Using the plugin you will create `Dialogue Assets` in the content browser - they contain the static data with some logical expressions (they are similar to behaviour trees, but not that complex). In those you will reference `Dialogue Participants` - they are objects implementing the proper interface functions.

In order to start a dialogue runtime you will need to provide an array of `Dialogue Participants` matching the ones referenced inside the dialogue. If the dialogue is started successfully you will get a `Dialogue Context` which can be used to control the dialogue and get information from its current state.

The `Dialogue Memory` will contain the visited nodes for each dialogue - this can be used for some of the conditions.

Both UI and serialization are outside of the scope of this plugin - we found them way too game specific to be included.
