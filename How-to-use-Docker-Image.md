# Prerequisites
Install Docker 
- ubuntu https://docs.docker.com/install/linux/docker-ce/ubuntu/
- debian https://docs.docker.com/install/linux/docker-ce/debian/
- fedora https://docs.docker.com/install/linux/docker-ce/fedora/
- centos https://docs.docker.com/install/linux/docker-ce/centos/
- arch `sudo pacman -s docker`


## TL;DR
```
git clone https://github.com/lu4p/ToRat.git
cd ./ToRat
sudo docker build . -t torat
sudo docker run -it -v "$(pwd)"/dist:/dist_ext torat
```

***

Clone this repo via git
```
git clone https://github.com/lu4p/ToRat.git
```

Change Directory to ToRat
```
cd ./ToRat
```

Build the Docker Container this will pull the https://hub.docker.com/r/lu4p/torat-pre image (rather big 1.51 GB in size because cross compilation for windows is needed)
```
sudo docker build . -t torat
```

Run the container will drop directly into ToRat Server shell the -v flag copies the binaries to the host file system
```
sudo docker run -it -v "$(pwd)"/dist:/dist_ext torat
```

Contents of `ToRat/dist` after docker run 
```
find ./dist
./dist/
./dist/dist
./dist/dist/client
./dist/dist/client/ToRat_client_linux
./dist/dist/client/ToRat_client-windows-4.0-amd64.exe
./dist/dist/server
./dist/dist/server/key.pem
./dist/dist/server/banner.txt
./dist/dist/server/cert.pem
./dist/dist/server/ToRat_server
```




