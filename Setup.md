# Setup (Linux)
You need to have golang, tor and openssl installed

```
apt install golang-go tor openssl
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
cd /etc/tor
sudo nano torrc
```
Append the following to the end of your torrc
```
HiddenServiceDir /var/lib/tor/torrat/
HiddenServiceVersion 3
HiddenServicePort 1337 127.0.0.1:1337
```
To start the Hidden Service tor needs to be restarted
```sudo service tor restart```
Now your Hidden Service is up and running
You will find your hostname in /var/lib/tor/torrat/

```
sudo cat /var/lib/tor/torrat/hostname
```

## Generate and Setup cryptographic keys
TorRAT uses a tls certificate to encrypt transport and a Rsa Keypair to save files encrypted to the clients disk.
The provided Keys are only for demonstration you will need to generate your own keys.

### Generate TLS certificate
```
cd ~/go/src/github.com/lu4p/genCert/
go run genCert.go --ca --ecdsa-curve P256 --host youronionadresshere.onion
```

This wil result in two files key.pem and cert.pem you need to replace the provided certificates in the ```~/go/src/github.com/lu4p/TorRat_server``` directory with the newly generated ones.
Then you need to change the cert in ```~/go/src/github.com/lu4p/TorRat_client/client/netclient.go``` to the content of cert.pem.

### Generate Rsa Keypair
```
openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:4096
openssl rsa -pubout -in private_key.pem -out public_key.pem
```

This wil result in two files key.pem an cert.pem you need to replace the provided keys with the newly generated ones.

The PrivateKey belongs in ```~/go/src/github.com/lu4p/TorRat_server/crypto/key.go```

The PublicKey belongs in ```~/go/src/github.com/lu4p/TorRat_client/crypto/key.go```

## Build the Server 
To build the Server run
```
go build
```
in the ```ToRAT_server``` directory

## Build Client for Windows
You can build the client on Linux by executing the following in the ```ToRAT_client``` directory.
```
env GOOS=windows GOARCH=amd64 go build ldflags "-s -w -H windowsgui"
```