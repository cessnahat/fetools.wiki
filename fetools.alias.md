## *class* AliasCommands
Object to store and manipulate alias commands.

Interact with an AliasCommands object like you would with a dictionary:
```python
>>> ac = AliasCommands()
>>> ac[".goodbye"] = "Shalom!"  # Add/set an alias
>>> ac[".goodbye"]  # View an alias
'Shalom!'
>>> del ac["goodbye"]  # Remove an alias
```
AliasCommands objects have `.items()`, `.keys()`, and `.values()` methods like a normal dictionary.


### AliasCommands.dumps(*client*)
