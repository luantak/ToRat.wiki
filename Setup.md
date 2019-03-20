# Setup (Linux)
You need to have golang and tor installed

```
sudo apt install golang-go tor -y
```

Then clone this repository with go get

```
go get -u github.com/lu4p/ToRat
```

This will get the programs imported in main.go

https://github.com/lu4p/ToRat_client

https://github.com/lu4p/ToRat_server

https://github.com/lu4p/genCert

therefore go get will complain that only packages can be imported but gets the programs anyway.
## Setup Tor
Open your torrc
```
sudo nano /etc/tor/torrc
```
Append the following to the end of your torrc
```
HiddenServiceDir /var/lib/tor/torrat/
HiddenServiceVersion 3
HiddenServicePort 1337 127.0.0.1:1338
```
To start the Hidden Service tor needs to be restarted
```
sudo service tor restart
```
Now your Hidden Service is up and running
You will find your hostname in /var/lib/tor/torrat/

```
sudo cat /var/lib/tor/torrat/hostname
```

## Generate and Setup cryptographic keys
ToRAT uses a TLS certificate to encrypt transport and a RSA Keypair to save files encrypted to the clients disk.

### Generate TLS certificate
```
cd ~/go/src/github.com/lu4p/genCert/
go run genCert.go --ca --host youronionadresshere.onion
cp *.pem ~/go/src/github.com/lu4p/ToRat_server
cat cert.pem
```
This will result in key.pem and cert.pem.
Then you need to change the cert in the serverCert var in ```~/go/src/github.com/lu4p/ToRat_client/client/netclient.go``` to the content of cert.pem.

## Build the Server 
To build the Server run
```
cd ~/go/src/github.com/lu4p/ToRat_server
go build
```

## Build Client for Windows
You can build the client on Linux by executing the following, it may also be useful to remove all log calls.
```
cd ~/go/src/github.com/lu4p/ToRat_client
env GOOS=windows GOARCH=amd64 go build --ldflags "-s -w -H windowsgui"
```
For testing the -H windowsgui flag can be omitted.

## Build Client for Linux

On Linux run
```
sudo apt install build-essential libtool autopoint -y
go get -u github.com/cretz/tor-static
cd ~/go/src/github.com/cretz/tor-static
go run build.go build-all
cd ~/go/src/github.com/lu4p/ToRat_client
go build -ldflags "-s -w"
```
This will build the client with embedded Tor.

## Build Client for Mac OS
Prerequisites:
    Normal build tools (e.g. Xcode command line tools)
    Libtool (e.g. brew install libtool)
    Autoconf and Automake (e.g. brew install automake)
    autopoint (can be found in gettext, e.g. brew install gettext)
        Note, by default this is assumed to be at /usr/local/opt/gettext/bin. Use -autopoint-path to change it.

Then run on MacOS
```
go get -u github.com/cretz/tor-static
cd ~/go/src/github.com/cretz/tor-static
go run build.go build-all
cd ~/go/src/github.com/lu4p/ToRat_client
env GOOS=darwin GOARCH=amd64 go build -ldflags "-s -w"
```
This will build the client with embedded Tor.
