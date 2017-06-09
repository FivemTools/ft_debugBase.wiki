# Arguments

* data: Array or String

# Examples

Client:
```
TriggerEvent("ft_debug:ClDebug", { data = "data" })
```

Server:
```
TriggerClientEvent("ft_debug:ClDebug", source, "data")
```
