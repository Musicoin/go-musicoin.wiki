
# Installation

```

**Install NodeJS related packages**

```
sudo apt-get install nodejs
sudo apt-get install npm
```

**Install git and screen if they are not installed**

```
sudo apt-get install git
sudo apt-get install screen
```


# Install go and compile a customized version of geth

Open a new `screen` session, and then execute as root:
```
screen
[ENTER]
sudo su -
cd ~
```

```
sudo apt-get update
sudo apt-get -y upgrade
sudo curl -O https://storage.googleapis.com/golang/go1.6.linux-amd64.tar.gz
sudo tar -xvf go1.6.linux-amd64.tar.gz
sudo mv go /usr/local
rm go1.6.linux-amd64.tar.gz
```

### Setting Go Paths

First, set Go's root value, which tells Go where to look for its files.

`sudo nano ~/.profile`

At the end of the file, add this line:

`export PATH=$PATH:/usr/local/go/bin`

Next, refresh your profile by running:

`source ~/.profile`


### Compile geth

`git clone https://github.com/Musicoin/blockchain.git`

`cd blockchain`

`make geth`

After it is successfully compiled, copy it so user can access it from any location of the machine.

`cp build/bin/geth /usr/bin`





# Connect the musicoin genesis blockchain

### If you are setting up listener:

You will need to run Geth with RPC, please add more flags accordingly:

`geth --datadir ~/.musicoin --networkid 55313716 --identity Musicoin --port 30303 --rpc --rpcapi=db,eth,net,web3,personal --rpcport 8545 --rpcaddr 127.0.0.1 --rpccorsdomain localhost console`

### If you are setting up miner node:

You may simply execute:
`geth --identity Musicoin --networkid 55313716 --datadir ~/.musicoin console`

And then create a wallet before mining

`personal.newAccount()`

then start mining with

`miner.start()`

`Ctrl+a then d` to detach current `screen` session. Geth console continues running in backend

