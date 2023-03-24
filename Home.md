# Axwabo.CommandSystem

Welcome to the custom SCP: Secret Laboratory **Command System** wiki!

This documentation covers various topics, most of which are for developers.

## Setup

To set up the plugin, refer to the [README](https://github.com/Axwabo/CommandSystem/)

## For Moderators

Check out these articles:

- [[Player Selection Stack | Stack]]
- [[Custom Player Selectors | Selectors]]

## Development

The [example project](https://github.com/Axwabo/CommandSystem/tree/main/Axwabo.CommandSystem.Example) contains quick samples if you do not want to read the entire documentation.

By continuing through the wiki, it is assumed that you have a basic knowledge and understanding of:

- C# topics: classes, attributes, enums
- polymorphism, inheritance
- plugin development either with the [Northwood Plugin API](https://github.com/northwood-studios/NwPluginAPI/) or [EXILED](https://github.com/Exiled-Team/EXILED/)
- Unity's component system
- structure of an SCP:SL player object (ReferenceHub, Inventory, PlayerRoleManager etc.)

After downloading the command system assembly, add it as a reference in your project.

**It is highly recommended to also reference [the helper library](https://github.com/Axwabo/SCPSL-Helpers) which was used to create this plugin.**

Get started by [[creating your first command | CommandBase]].