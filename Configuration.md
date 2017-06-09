## Configuration
```
template = "honeytrap"
```
```
[delays]
push_every = "10s"
freeze_every = "10s"
stop_every = "30s"
```

```
[[backend.honeytrap]]
host = "http://api.honeytrap.io/"
token = "b0b6e462-ef0b-11e6-abc7-0fb6247f5820"
```

```
[[backend.file]]
file = "/store/files/pushers.pub"
ms = "50s"
max_size = 3000
```

A Slack webhook can be configured, if sending notifications to Slack chatrooms is desired.
To do so, create a token using this [guide](https://get.slack.help/hc/en-us/articles/215770388-Create-and-regenerate-API-tokens) and add it to the configuration file. Multiple hooks can be used, just add more ```[[backend.slack]]``` sections to the configuration file.

```
[[backend.slack]]
key = "slack.1"
host = "https://hooks.slack.com/services/"
token = "QUITELONG/EXAMPLE/TOKEN"
```

A ```channel```  acts as a filter for sending the data to each backend.
```
[[channel]] 
backends = ["console", "elasticsearch"] 
#categories = ["sessions", "containers", ".*"] 
#sensors = ["sessions-start", "containers-open", ".*"] 
#events = ["connection-open", "connection-closed", ".*"]
```
The ```housekeeper``` manages LXC containers, stopping, starting and freezing them on demand.
```
[housekeeper]
every = "10s"
```

The services section can be used to define a web server on the container...
```
[[services]]
service = "http"
enabled = "true"
port = ":8080"
```

and to allow shell access.
```
[[services]]
service = "ssh"
port = ":8022"
banner = "SSH-2.0-OpenSSH_6.6.1p1 2020Ubuntu-2ubuntu2"
#key = "./perm/perms"
```

Logs are directly displayed in the shell by default.
```
[[logging]]
output = "stdout"
level = "debug"                  
```
