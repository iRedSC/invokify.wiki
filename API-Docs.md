## `InvokeEngine`
```py
class InvokeEngine:
    commands: dict[str, Command]
```

In the follow examples we will assume the following:
```py
engine = InvokeEngine()
```
---

### `.command`
```py
engine.command(
        self,
        func: Union[callable, Command, meta] = None,
        name: str = None,
        aliases: list[str] = None,
    ) -> Command
```
Turns the decorated function into a `Command` object. This will also add the command to the engine's `commands` property, which is used to parse the command from a list of values.

By default `name` will be set to the name of the decorated function. Name is also not replaced when using aliases.

It is possible to add commands to multiple engines by stacking their decorators.

Examples:
<details>
<summary>Simple Decorator</summary>

```py
@engine.command
def greet(user: str):
    ...

```
</details>

<details>
<summary>Change Command Name</summary>

```py
@engine.command(name="welcome")
def greet(user: str):
    ...

assert greet.name == "welcome" # True
```
</details>

<details>
<summary>Change Aliases</summary>

```py
@engine.command(aliases=["welcome", "hello"])
def greet(user: str):
    ...

assert greet.name == "greet" # True
assert greet.aliases == ["welcome", "hello"] # True
```
</details>

---

### `.parse`
```py
engine.parse(
        command_list: list[any],
        _command: Command = None,
        _callstack: list[Command] = None,
    ) -> tuple[Command, tuple[any, ...], tuple[Command, ...]]
```
Recursively traverses the engine's command list, and any subcommands until no match can be found. Returns a `tuple` with the following values:
 
 1. `Command`: The lowest command/subcommand that could be found.
 2. `tuple[any, ...]`: The rest of the list once no more subcommands could be found.
 3. `tuple[Command, ...`: The callstack; A tuple of the all commands that were traversed. 

The result can be unpacked like so:
```py
cmd, args, cs = engine.parse(...)

# if you don't need any arguments or the callstack
cmd, *_ = engine.parse(...)
```
---

## `Command`
```py
class Command:
    func: callable
    name: str
    aliases: list[str]
    requires: dict[str, bool]
    injections: dict[str, any]
    children: dict[str, "Command"]
    helptext: str = None
```

You will generally only create `Command` objects with either the `@engine.command` decorator, or the `@command.subcommand` decorator.

---

### `.subcommand`
```py
cmd.subcommand(
        self,
        func: Union[callable, "Command", meta] = None,
        name: str = None,
        aliases: list[str] = None,
    ) -> Command
```