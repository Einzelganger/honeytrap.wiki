## Installation from source
> Note: when running this tutorial on a Raspberry Pi, it should have an operating system with a kernel that supports LXC containers. Honeytrap has been tested on a [RasPi Ubuntu](https://ubuntu-pi-flavour-maker.org/download/) installation successfully. The official Ubuntu website provides a [guide](https://developer.ubuntu.com/core/get-started/raspberry-pi-2-3) to installing Ubuntu on a RasPi.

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
> Note: Since the Raspberry Pi uses an ARM architecture, the command slightly differs. ```lxc-create -t download -n honeytrap -- --dist ubuntu --release xenial --arch armhf```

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

