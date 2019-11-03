## TL;DR
```
git clone https://github.com/lu4p/ToRat.git
cd ./ToRat
sudo docker build . -t torat
sudo docker run -it -v "$(pwd)"/dist:/dist_ext torat
```

# Prerequisites
1. Install Docker on Linux
     - ubuntu https://docs.docker.com/install/linux/docker-ce/ubuntu/
     - debian https://docs.docker.com/install/linux/docker-ce/debian/
     - fedora https://docs.docker.com/install/linux/docker-ce/fedora/
     - centos https://docs.docker.com/install/linux/docker-ce/centos/
     - arch `sudo pacman -s docker`

# Install

***

1. Clone this repo via git
```
git clone https://github.com/lu4p/ToRat.git
```

2. Change Directory to ToRat
```
cd ./ToRat
```

3. Build the Docker Container own 
- you need to build a part of the container yourself to get a own onion address and certificate all prerequisites are met by the prebuilt torat-pre image in other to make quick build times possible
- This will pull the https://hub.docker.com/r/lu4p/torat-pre image (rather big 1.51 GB in size because cross compilation for windows is needed)sudo docker build . -t torat 
- this step takes 3m6,585s (including pulling all layers from docker hub) on my system can vary greatly depending on your system resources and internet bandwidth

```
sudo docker build . -t torat
```

4. Run the container 
- will drop directly into ToRat Server shell
- the -v flag copies the compiled binaries to the host file system 
- to connect a machine to the server shell just run one of the client binaries on another system
```
sudo docker run -it -v "$(pwd)"/dist:/dist_ext torat
```

Contents of `ToRat/dist` after docker run 
```
$ find ./dist
./dist/
./dist/dist
./dist/dist/client
./dist/dist/client/ToRat_client_linux                   # linux client binary
./dist/dist/client/ToRat_client-windows-4.0-amd64.exe   # windows client binary
./dist/dist/server
./dist/dist/server/key.pem                              # tls private-key
./dist/dist/server/banner.txt                           # banner
./dist/dist/server/cert.pem                             # tls cert
./dist/dist/server/ToRat_server                         # linux server binary
```




