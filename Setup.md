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
sudo nano /etc/tor/torrc
```
Append the following to the end of your torrc
```
HiddenServiceDir /var/lib/tor/torrat/
HiddenServiceVersion 3
HiddenServicePort 1337 127.0.0.1:1337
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
The provided Keys are only for demonstration you will need to generate your own keys.

### Generate TLS certificate
```
cd ~/go/src/github.com/lu4p/genCert/
go run genCert.go --ca --ecdsa-curve P256 --host youronionadresshere.onion
cp *.pem ~/go/src/github.com/lu4p/ToRat_server
```
This will result in key.pem and cert.pem.
Then you need to change the cert in the serverCert var in ```~/go/src/github.com/lu4p/ToRat_client/client/netclient.go``` to the content of cert.pem.

### Generate Rsa Keypair
```
openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:4096
openssl rsa -pubout -in private_key.pem -out public_key.pem
```

This wil result in two files private_key.pem and public_key.pem you need to replace the provided keys with the newly generated ones.

The PrivateKey belongs in ```~/go/src/github.com/lu4p/ToRat_server/crypto/key.go```

The PublicKey belongs in ```~/go/src/github.com/lu4p/ToRat_client/crypto/key.go```

## Build the Server 
To build the Server run
```
cd ~/go/src/github.com/lu4p/ToRat_server
go build
```

## Build Client for Windows
You can build the client on Linux by executing the following
```
cd ~/go/src/github.com/lu4p/ToRat_client
env GOOS=windows GOARCH=amd64 go build ldflags "-s -w -H windowsgui"
```