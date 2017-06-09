## Configuration
The template name, to be left as-is.
```
template = "honeytrap"
```

Store log data in a file. After the file reaches the max_size (KB), it continues in a new file.
```
[[backend.file]]
file = "/store/files/pushers.pub"
ms = "50s"
max_size = 3000
```

A Slack web hook can be configured, if sending notifications to Slack chat rooms is desired.
To do so, create a token using this [guide](https://get.slack.help/hc/en-us/articles/215770388-Create-and-regenerate-API-tokens) and add it to the configuration file. Multiple hooks can be used, just add more ```[[backend.slack]]``` sections to the configuration file.

```
[[backend.slack]]
key = "slack.1"
host = "https://hooks.slack.com/services/"
token = "QUITELONG/EXAMPLE/TOKEN"
```

A ```channel```  acts as a filter for sending the data to each backend. Instead of defining sensors, events or categories individually, it is also possible to use regular expressions. For example, ```[".*"]``` can be used instead of the values below.
```
[[channel]] 
backends = ["console", "elasticsearch"] 
#categories = ["sessions", "containers"] 
#sensors = ["sessions-start", "containers-open"] 
#events = ["connection-open", "connection-closed"]

```
The ```housekeeper``` manages LXC containers, stopping, starting and freezing them.
```
[housekeeper]
every = "10s"
```

This section applies to the housekeeper and defines when it should freeze or stop a LXC container or push the activity logs to the backends.
```
[delays]
push_every = "10s"
freeze_every = "10s"
stop_every = "30s"
```

The services section can be used to enable a web server on the container...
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

The LXC container system logs, are directly displayed in the shell by default.
```
[[logging]]
output = "stdout"
level = "debug"                  
```
