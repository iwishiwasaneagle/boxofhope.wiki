Follow [this video](https://fb.watch/4Y3MU3stBb/) to get a setp-by-step guide on how to install all box of hope packages. 

```bash
####################
### DEPENDENCIES ###
####################
sudo apt-get install cmake gcc libboost-all-dev 
# Install libnfc 
sudo apt-get install libnfc-dev
echo -e "device.name = \"PN532 over I2C\"\ndevice.connstring = \"pn532_i2c:/dev/i2c-1\"" | sudo tee /etc/nfc/libnfc.conf
# Install libcurl
sudo apt-get install libcurl4 libcurl4-openssl-dev
# Install wiringPi
git clone https://github.com/iwishiwasaneagle/wiringPi /opt/wiringPi
cd /opt/wiringPi
sudo ./build install

# Install docker and start mongoDB container
mkdir /opt/docker
cd /opt/docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
newgrp docker
sudo systemctl enable --now docker

sudo docker run -d -p 27017:27017 -v ~/data:/data/db --name mongo ivanmarban/armhf-mongodb

###########
### BOH ###
###########

git clone git@github.com:iwishiwasaneagle/boxofhope.git /opt/boxofhope

# Install webapp dependencies
cd /opt/boxofhope/webapp
npm install

# Install api dependecies
cd /opt/boxofhope/api
npm install

# Build io_server
cd /opt/boxofhope/io_server
cmake -S . -B build
cmake --build build

# Run all 3 items in 1 tmux window as follows
tmux
cd /opt/boxofhope/webapp
npm start
# Enter the command : Ctrl-b + " 
# This splits the window horizontally
cd /opt/boxofhope/api
npm start
# Enter the command : Ctrl-b + % 
# This splits the window vertically
cd /opt/boxofhope/io_server
sudo ./build/io_server -r --api http://jheraspi.local:3001 --user 192.168.0.40
```

You may wish to run BOH on your raspberry pi but access the everything on your local machine. This is not possible with `io_server`, however `webapp` and `api` can be easily routed via SSH to your local machine. Simply run
```bash
ssh -NL 3000:localhost:3000 [USER]@[RPI_IP] -L 3001:localhost:3001 [USER]@[RPI_IP]
```
Then access `webapp` at `https://localhost:3000` and `api` at `https://localhost:300` with full access via Firefox debug console or Postman.

## YouTube Tutorial

If you need more help with setting up the software for your own Box of Hope, check out out Software Setup Tutorial Video on [YouTube](https://youtu.be/nG4Cgt_xKiQ).