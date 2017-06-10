# Arguments

* data: Array or String

# Examples

Client:
```
TriggerEvent("ft_debugBase:ClDebug", { data = "data" })
```

Server:
```
TriggerClientEvent("ft_debugBase:ClDebug", source, "data")
```
