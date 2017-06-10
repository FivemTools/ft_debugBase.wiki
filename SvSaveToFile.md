# Arguments

* text: String
* name: String

# Examples

Client:
```
TriggerEvent("ft_debugBase:SvSaveToFile", "text", "debug")
```

Server:
```
TriggerClientEvent("ft_debugBase:SvSaveToFile", source, "text", "debug")
```
