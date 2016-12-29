Since it did not work with apt install npm, (it got an old version of nodejs). I'm just writing this as a reminder for people with no nodejs experience. (Like me)

`#Update apt`  
`sudo apt update`  
`#Install nvm`  
`wget -qO- https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash`  
`#Install this`  
`sudo apt install -y git build-essential libssl-dev npm`  
Log out and in again.  
`#Install nodejs, newest version`  
`nmv install node`  
`#Get openKB, install and start it`  
`git clone https://github.com/mrvautin/openKB.git && cd openKB`  
`npm install`  
`npm start`  