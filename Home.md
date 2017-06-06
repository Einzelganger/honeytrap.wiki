# Honeytrap [![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/honeytrap/honeytrap?utm_source=badge&utm_medium=badge&utm_campaign=&utm_campaign=pr-badge&utm_content=badge) [![Go Report Card](https://goreportcard.com/badge/honeytrap/honeytrap)](https://goreportcard.com/report/honeytrap/honeytrap) [![Build Status](https://travis-ci.org/honeytrap/honeytrap.svg?branch=master)](https://travis-ci.org/honeytrap/honeytrap)


<img src="honeytrap_icon-small.png"/>

## What is Honeytrap?
Honeytrap is a honeypot framework written in Go, that isolates each attacker in it's own LXC container. On subsequent attacks, the attacker will be presented with the same container, making monitoring their actions easier. The container events and user sessions can be monitored with an HTTP and WebSocket API. Notifications can be sent to Slack channels. 

## Installation from source

First, install the libraries libpcap-dev for network monitoring, and lxc1 and lxc-dev for container services. 
We also need gcc and pkgconfig to compile the Honeytrap package.
```
apt install -y libpcap-dev lxc1 lxc-dev gcc pkg-config
```

Honeytrap is written in Go, so we download the Go language from Google.
```
cd /usr/local
wget https://storage.googleapis.com/golang/go1.8rc3.linux-amd64.tar.gz
tar vxf go1.8rc3.linux-amd64.tar.gz
```

Create a directory for the Honeytrap installation.
```
mkdir /opt/honeytrap
```

Set the Go environment variables for your shell. Add the following to *~/.bashrc*.
```
export GOPATH=/opt/honeytrap
export PATH=$PATH:/usr/local/go/bin/
```

And apply these changes:
```
source ~/.bashrc
```

Now, let's download the application.
```
cd /opt/honeytrap/
go get github.com/honeytrap/honeytrap
```

Copy the sample configuration file for usage.
```
cp ./src/github.com/honeytrap/honeytrap/config.toml.sample /opt/honeytrap/config.toml
``` 
Create a LXC container base image, so Honeytrap can start this when required.
```
$ lxc-create -t download -n honeytrap -- --dist ubuntu --release xenial --arch amd64
```

Now we have to run a script from this source repository.
This script will create a chrooted environment for LXC with Apache, curl, wget and an SSH server.
First cd to the location of this repo and set the executable bit on the *container.sh* script in the *contrib* folder and run it with sudo.
```
honeypot/contrib$ chmod +x container.sh
honeypot/contrib$ sudo ./container.sh
``` 
Congratulations, the setup is done and testing can begin!
Start Honeytrap with the following command:
```
$GOPATH/bin/honeytrap --config $GOPATH/config.toml 

```
Try connecting to the honeypot, with the password ubuntu:
```
ssh -p 8022 ubuntu@localhost
```


## API
Honeytrap exposes a specific API which allows us to easily retrieve data about sessions and events which are occurring within the deployed instance. This API allows anyone using the project to expose an interface to showcase the different occurring sessions running on the instance.

More information:
- The **HTTP API** manual can be found [here](HTTP-API.md) 
- The  **WebSocket API** manual can be found [here](WebSocket-API.md) 


## Contribute

Contributions are [welcome](Contribution_Guide).

## About
Marija is created by Dutchcoders. Find us [here](About).

