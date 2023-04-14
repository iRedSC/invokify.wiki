## `InvokeEngine`
In the follow examples we will assume the following:
```py
engine = InvokeEngine()
```
---
```py
@engine.command(name: str = None, aliases: list[str] = None) -> Command
```
By default `name` will be set to the name of the decorated function. Name is also not replaced when using aliases.

---