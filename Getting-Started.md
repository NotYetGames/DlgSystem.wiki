 Installation, upgrading, demo scene, and quick start

- [1. Enabling the plugin](#1-enabling-the-plugin)
  - [Engine Plugin](#engine-plugin)
  - [Project Plugin](#project-plugin)
    - [Compile the Plugin yourself](#compile-the-plugin-yourself)

# 1. Enabling the plugin

## Engine Plugin

After [buying](https://bit.ly/DlgMarketplace) and downloading the plugin from Epic Games Launcher, close your project in Unreal Engine and reopen it again.

Then go to **Edit -> Plugins** and under the **Installed Section** in the **Misc Category** enable the plugin

![Enable_EnginePlugin](uploads/f5c2233298935619288b78c748782888/Enable_EnginePlugin.png)

## Project Plugin

After downloading the plugin and putting it inside your `<YOUR_PROJECT_PATH>/Plugins/` folder, close your project in Unreal Engine and reopen it again.

Then go to **Edit -> Plugins** and scroll down until you see the **Project Section**, click on it and enable the plugin.

![Enable_ProjectPlugin](uploads/4f6582f5c136897230f7543e5150d884/Enable_ProjectPlugin.png)

### Compile the Plugin yourself

ℹ️ NOTE: An [Example Project is here](https://github.com/NotYetGames/NotYetDlgSystemExample)

- Install [Visual Studio](https://visualstudio.microsoft.com/vs/)
- Setup [Visual Studio for Unreal Engine](https://docs.unrealengine.com/en-US/Programming/Development/VisualStudioSetup/index.html)
    - To add C++ tools to your VS installation, make sure you select **Game development with C++** under Workloads.
