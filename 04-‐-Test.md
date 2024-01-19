# How to test

The [Test](https://github.com/Distractic/LethalCompanyTemplate/tree/main/Test) project in the solution allows you to test your plugin.

Command to test the plugin:

```bash
dotnet test -p:StartGame=false
```

## Tips

- You should only test classes that are not linked to Unity Engine components.
- Every feature linked to a game component must be tested in-game.
- If you're simulating a Unity Engine class, you're probably on the wrong way.





