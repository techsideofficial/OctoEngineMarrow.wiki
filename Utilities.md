## Logging
This will log any message to the console, while logging it to a file at the same time.
### Message
Usage:
```csharp
OctoEngine.MarrowFramework.Internal.ModLog.LogMessage("YOUR MESSAGE");
```
This will log as:
```
[Log] YOUR MESSAGE
```

### Warning
Usage:
```csharp
OctoEngine.MarrowFramework.Internal.ModLog.LogWarn("YOUR WARNING");
```
This will log as:
```
[Warn] YOUR WARNING
```

### Error
Usage:
```csharp
OctoEngine.MarrowFramework.Internal.ModLog.LogError("YOUR ERROR");
```
This will log as:
```
[Error] YOUR ERROR
```


## TempStorage
This allows you to write temporary files to store any string you want.
### Writing values
Usage:
```csharp
OctoEngine.TempStorage.WriteTempValue("NAME", "VALUE");
```
This will create a temp file called `NAME` with a value of `VALUE`.

### Reading values
#### Read value
Usage:
```csharp
OctoEngine.TempStorage.ReadTempValue("NAME");
OctoEngine.TempStorage.ReadTempLines("NAME");
```
This will return a string with the contents of the temp file called `NAME`.

#### Read lines
Usage:
```csharp
OctoEngine.TempStorage.ReadTempLines("NAME");
```
This will return a list of strings containing each line of the temp file called `NAME`.

### Deleting values
```csharp
OctoEngine.TempStorage.DeleteTempValue("<NAME>");
```
This will delete the temp file called `NAME`.