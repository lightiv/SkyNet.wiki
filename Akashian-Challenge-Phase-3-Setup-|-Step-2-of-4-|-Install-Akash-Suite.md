## Install Akash Suite

We are going to use the binaries, install the latest version via godownloader with:

Maker you are in your home directory:

```
cd ~/
```

INSTALL TO. ‘/bin’ WITH:

```
curl https://raw.githubusercontent.com/ovrclk/akash/v0.7.8-rc3/godownloader.sh | sh
```
The final step is to make sure that the akash binaries are available in your shell PATH.  
> This [page](https://stackoverflow.com/questions/14637979/how-to-permanently-set-path-on-linux-unix) contains instructions for setting the PATH on Linux.

`sudo nano ~/.bashrc`

Go to the bottom of the file and add/edit (~/bin might already be there):

`export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/usr/local/go/bin:/sbin:/bin:/snap/bin:~/bin:/usr/local/go/bin"`

Save the file and type:

`source .bashrc`

## Configure the Akash Client
```
AKASHCTL_NODE=rpc.akashtest.net:26657
AKASHCTL_CHAIN_ID=testnet-v4

export AKASHCTL_HOME="$PWD/home"
mkdir -p "$AKASHCTL_HOME"

./bin/akashctl config node            "$AKASHCTL_NODE"
./bin/akashctl config chain-id        "$AKASHCTL_CHAIN_ID"
./bin/akashctl config keyring-backend test
./bin/akashctl config broadcast-mode  block
./bin/akashctl config trust-node      true
./bin/akashctl config indent          true
./bin/akashctl config output          json
```

The final step is to make sure that the akash binaries are available in your shell PATH.  
> This [page](https://stackoverflow.com/questions/14637979/how-to-permanently-set-path-on-linux-unix) contains instructions for setting the PATH on Linux.

```
sudo nano ~/.bashrc
```

Go to the bottom of the file and add/edit (~/bin might already be there):

```
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:~/bin"
```

Save the file and type:

```
source .bashrc
```


***

## Initiate the Blockchain

```
akashd init <TEAM NAME>
```

The above command will create the necessary configurations under ~/.akashd with the below structure:  
├── config  
│   ├── app.toml  
│   ├── config.toml  
│   ├── genesis.json  
│   ├── node_key.json  
│   └── priv_validator_key.json  
└── data  
    └── priv_validator_state.json  


#### Generate a Provider key:

Add a Key using the following.  This will tie it to your <TEAM NAME>

```
export TEAM=<TEAM NAME> + <-Provider> (SkyNet-Provider)  
akashctl keys add $TEAM   
-- keyring passphrase: **************
```  

**Important:** Memorize your Keyring Passphrase and store it in a safe place should you forget it. **

The output of the above should look like this:

> Enter keyring passphrase: **************  
> - name: <Team Name>  
>   type: local  
>   address: akash*****************************************  
>   pubkey: akashpub1add***********************************************  
>   mnemonic: ""  
>   threshold: 0  
>   pubkeys: []  


**Important** write this 24 WORD MNEMONIC phrase in a safe place.  
It is the only way to recover your account if you ever forget your password.  

<24 WORD MNEMONIC>

#### Go to the faucet and request funds with the new address you just created.  You will need funds later in this guide

[Akash Faucet by Vitwit](https://akash.vitwit.com/faucet)

#### Verify you received funds:

```
akashctl query account <address from above> --node "tcp://rpc.akashtest.net:26657"
```

## Download the Kustomization Configuration
```
curl -s -o kustomization.yaml https://raw.githubusercontent.com/ovrclk/akash/master/_docs/examples/provider/kustomization.yaml
```

## Configure the Node:

#### Fetch released Genesis into akaskd's config directory

```
curl -s curl https://raw.githubusercontent.com/ovrclk/net/master/latest/genesis.json > ~/.akashd/config/genesis.json
```

### ["Step 3 of 4 | Install Go and Deploy"](https://github.com/lightiv/SkyNet/wiki/Akashian-Challenge-Phase-3-Setup-%7C-Step-3-of-4-%7C-Install-Docker,-Go,-kubectl-and-Deploy)
***

