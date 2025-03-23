# CommandBase

The `Axwabo.CommandSystem.CommandBase` class is the core of creating commands.

See also:

- [[how to register commands | Registration]]
- [[targeting commands | Targeting]]
- [[container commands | Container]]

You can specify common properties using attributes, with [[resolvers | Resolvers]] or by overriding them.

Register your command in the Remote Admin, Server Console or the Client Console ([what's the difference?](#command-handlers)) using the `Axwabo.CommandSystem.Attributes.CommandTargetAttribute`

> [!NOTE]
> Setting the description is done with the `Axwabo.CommandSystem.Attributes.CommandDescriptionAttribute` and not ~~`System.ComponentModel.DescriptionAttribute`~~

There is an attribute to set each of the following properties: `Name` `Description` `Aliases` `Usage` `MinArguments`

Alternatively, the `Axwabo.CommandSystem.Attributes.CommandPropertiesAttribute` allows you to set `Name` `Description` `Aliases` `MinArguments` in one attribute.

> [!IMPORTANT]
> A command **must** specify its name in one of the ways described above (otherwise, an exception is thrown) and override the `Execute` method.
> The latter method takes in an `ArraySegment<string>` and a `CommandSender` - and returns a `CommandResult`

Example:

```csharp
using System;
using Axwabo.CommandSystem.Attributes;
using Axwabo.CommandSystem.Commands;

[CommandProperties(CommandHandlerType.RemoteAdmin, "myCommand", "My description", "myAlias")]
public sealed class MyCommand : CommandBase
{

    protected override CommandResult Execute(ArraySegment<string> arguments, CommandSender sender)
    {
        return "Hello, World!"; // implicitly converted to a CommandResult
    }

}
```

Same command with overrides:

```csharp
using System;
using Axwabo.CommandSystem.Attributes;
using Axwabo.CommandSystem.Commands;

[RemoteAdminCommand] // handler types must be specified using attributes (if applicable)
[CommandTarget(CommandHandlerType.RemoteAdmin)] // same as above
public sealed class MyCommand : CommandBase
{

    public override string Name => "myCommand";

    public override string Description => "My description";

    public override string[] Aliases { get; } = ["myAlias"];

    protected override CommandResult Execute(ArraySegment<string> arguments, CommandSender sender)
    {
        return CommandResult.Succeeded("Hello, World!");
    }

}
```

# CommandResult

A `CommandResult` struct stores the response string and a bool indicating whether the command executed successfully.

You can create a `CommandResult` in one of the following ways:

- Calling the [string-only constructor](#string-only-constructor)
- Calling the constructor with signature `(bool, string)` to specify whether the command was successful
- Invoking the static method `CommandResult.Succeeded(string)`
- Invoking the static method `CommandResult.Failed(string)`

> [!TIP]
> Multiple implicit casts make it easier to create a `CommandResult`
> - `string` (based on the [string-only constructor](#string-only-constructor))
> - `bool` (response will be `null`)
> - `(string, bool)` `(bool, string)`
> - `Enum` conversion happens using [[result translation | Translations]]
    >   - Up to 4 objects can be passed in using a tuple, for example: `(Enum, object, object)`

> [!CAUTION]
> When using the implicit string cast, `null` will be converted as a null string, leading to an exception. Use `CommandResult.Null` in nullable result (`CommandResult?`) contexts.

## String-only constructor

Invoking the constructor that only takes in a string will treat the response as failing if it begins with an  `!` (exclamation point).
The first exclamation point is trimmed from the start.

If you want the `!` symbol to be the first character of your message, create the `CommandResult` in a different way.

# Execution sequence

1. Ensure that the sender is a player if the command is [player-only](#player-only)
2. Permissions are checked
3. A [pre-execution filter](#pre-execution-filter) may intercept the execution here
4. Minimum argument count is checked
5. The overriding command's `Execute` method is invoked

## Player-Only

Add the `PlayerOnlyCommandAttribute` to the class to specify that the command can only be executed by players.

Implement the `IPlayerOnlyCommand` to specify a custom message when the sender is not a player.
If the `OnNotPlayer` method returns `CommandResult.Null`, the [execution sequence](#execution-sequence) continues at step 4.

> [!WARNING]
> Only return `CommandResult.Null` if there won't be an attempt to get the player from the sender.
> Proceeding with execution when the sender isn't a player might lead to an exception.

## Pre-Execution Filter

Implement the `IPreExecutionFilter` interface in the command class to add certain custom conditions before the command is executed.
If the `OnBeforeExecuted` method returns `CommandResult.Null`, the [execution sequence](#execution-sequence) continues at step 4.

> [!CAUTION]
> Returning `null` will be implicitly converted as a null string, leading to an exception. Use `CommandResult.Null` to allow execution to continue.

# Command Handlers

## Remote Admin

A command registered in this handler can be executed through the Text-Based Remote Admin.
The base-game handler is `RemoteAdminCommandHandler`

The attribute is `RemoteAdminCommand` which uses `CommandHandlerType.RemoteAdmin`

## Server Console

These commands can only executed by someone who has access to the dedicated server's console.
Also known as the `GameConsoleCommandHandler` and not to be confused with the [ClientCommandHandler](#client-console)

The attribute is `ServerCommand` which uses `CommandHandlerType.ServerConsole`

## Client Console

Client commands are invoked by opening the game console (`~` or &#96;) **on the client**, then typing the command with a `.` prefix.

The attribute is `ClientCommand` which uses `CommandHandlerType.Client`

# Permissions

Most commands should be restricted to certain groups of staff.

You can specify a required permission by [creating your own permission checker](#custom-permissions) and overriding the `Permissions` property
or by adding one of the following attributes from the `Axwabo.CommandSystem.Permissions` namespace:

- `StringPermissionsAttribute`
- `VanillaPermissionsAttribute`
- `OneOfVanillaPermissionsAttribute`
- `AllVanillaPermissionsAttribute`

Multiple permission attributes can be specified and if there is more than one, they will be combined into a
`CombinedPermissionChecker` which ensures that all permissions are present.

## Custom Permissions

A `CommandBase` itself may implement the `IPermissionChecker` interface and will also be resolved as a permission checker.

The `CheckPermission` method takes in a `CommandSender` and returns a `CommandResult`

If the returned result's `Succeeded` field is false, that signifies a failed permission check.

[[Attribute resolvers | Resolvers]] can be used to add permission checkers to a command.

Built-in, attribute-based and resolved permissions along with the command instance (if it implements `IPermissionChecker`) are aggregated. The return value of `BaseCommandPropertyManager.ResolvePermissionChecker` is:

| Checker Count | Return Value                                    |
|---------------|-------------------------------------------------|
| 0             | `null`                                          |
| 1             | The one permission checker                      |
| Any other     | A `CombinedPermissionChecker` with all checkers |
