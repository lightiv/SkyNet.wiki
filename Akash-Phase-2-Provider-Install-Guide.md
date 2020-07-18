# Install Akash Suite

We are going to use the binaries, install the latest version via godownloader with:

Maker you are in your home directory:

```
cd ~/
```

INSTALL TO. ‘/bin’ WITH:

```
curl -sSfL https://raw.githubusercontent.com/ovrclk/akash/master/godownloader.sh | sh -s -- v0.7.7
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
akashd init <TEAM NAME> --chain-id <NAME OF THE CHAIN e.g. testnet-v3>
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


#### Generate a key for validating:

Add a Key using the following.  This will tie it to your <TEAM NAME>

```
export TEAM=<TEAM NAME>  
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


## Configure the Node:

### Download the Genesis and Sync with Seed Nodes

#### Fetch released Genesis into akaskd's config directory

```
curl -s curl https://raw.githubusercontent.com/ovrclk/net/master/latest/genesis.json > ~/.akashd/config/genesis.json
```

#### Add seed nodes and persistent peers in config.toml

```
nano ~/.akashd/config/config.toml
```

In the file you just opened, find the following section and add the seed and persistent peer nodes, the values should be separated by a comma (,) for each key:

```
seeds = "f880caddd030682756c6202fcd424ca7579f9c15@outpost-1.akashtest.net:26656,57d615d2d5e2045b70ab1f13039acb4184a0bb51@outpost-2.akashtest.net:26656,4b0615db2ccef17f4a8faf44ea5927c3ed9d5c07@outpost-3.akashtest.net:26656,6c70867055e50a50116d92e60fe3906f8c39b803@seed-1.akashtest.net:26656,5d8318e68e34d73722a186dea48cc32c1bcddca1@seed-2.akashtest.net:26656,f30d93281c550fb818fe49beed66814576fc914c@eastgate-1.akashtest.net:26656"
```


```
persistent_peers = ""
```

***

# Provider Operations:

Create the provider:

First create the “provider.yaml”
	
```
	cd ~/
	nano ~/.akashd/config/provider.yaml
```

Paste the following:

```	
        host: http://localhost:8080
        attributes:
          - key: challenge
          value: phase2
          - key: team-name
          value: <your-actual-team-name-here>
          - key: region
          value: us-west
```

## Create Your Provider and Send to the Network

Send the transaction:

```
akashctl tx provider create ~/.akashd/config/provider.yaml --from TeamName --chain-id testnet-v3 --fees 5000akash --node "tcp://rpc.akashtest.net:26657"
```

•	To update provider information, change ‘create’ to ‘update’.  Note the above command will use Akash' node to execute the command

To query your provider:
```
	akashctl q provider get $(akashctl keys show <key> -a)
```

To list all providers:
```
	akashctl q provider list
```


***

# Start Your Provider Node As Provider Daemon

#### Our preferred method is to use a service to start the node

Fetch akashd location path and use it for 'WorkingDirectory' & 'ExecStart' in the next step

```
which ~/bin/akashd
```

#### The above command will output the following:

> /home/<USER.NAME>/bin/akashd


#### Make akashd a system service

```
sudo nano /lib/systemd/system/akashd_provider.service
```

#### Paste the following into the above akashd_provider.service files:

> [Unit]  
> Description=Akash Provider Daemon  
> After=network-online.target  
> 
> StartLimitIntervalSec=0  
> 
> [Service]  
> Type=simple  
> Restart=always  
> User=<USER.NAME>  
> TimeoutStopSec=90s
> 
> WorkingDirectory=/home/<USER.NAME>/bin/  
> ExecStart=/home/<USER.NAME>/bin/akashctl provider run --from <MyKey> --node "tcp://rpc.akashtest.net:26657"
> 
> [Install]  
> WantedBy=multi-user.target

#### Enable and start the system service using:

```
sudo systemctl enable akashd.service  
sudo systemctl start akashd.service
```

#### For a one-time start use:

```
akashctl provider run --from <MyKey> --node "tcp://rpc.akashtest.net:26657"
```

### Note the above is for the provider daemon.  Greater success was obtain by running the commands again Akash's servers such as with the following:

```
akashctl tx provider create ~/.akashd/config/provider.yaml --from TeamName --chain-id testnet-v3 --fees 5000akash --node "tcp://rpc.akashtest.net:26657"
```

#### With any command you would run add the '--node "tcp://rpc.akashtest.net:26657"' so that it runs against Akash's node




