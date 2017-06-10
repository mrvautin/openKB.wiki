### Update apt
`sudo apt-get update`

### Install [nvm](https://github.com/creationix/nvm)
`wget -qO- https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash`  

### Install dependencies
`sudo apt-get install -y git build-essential libssl-dev`  

Log out and in again.  

### Install Node.js, newest version
`nvm install node`

### Get openKB, install and start it  
`git clone https://github.com/mrvautin/openKB.git && cd openKB`  
`npm install`  
`npm start`  

## Run in Production
To run openKB in production mode, use [PM2](https://github.com/mrvautin/openKB#running-in-production).