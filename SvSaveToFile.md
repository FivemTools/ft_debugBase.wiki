# Arguments

* text: String
* name: String

# Examples

Client:
```
TriggerEvent("ft_debugPlayer:SvSaveToFile", "text", "debug")
```

Server:
```
TriggerClientEvent("ft_debugPlayer:SvSaveToFile", source, "text", "debug")
```
