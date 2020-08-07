# Install Akash Suite

We are going to use the binaries, install the latest version via godownloader with:

Maker you are in your home directory:

```
cd ~/
```

INSTALL TO. ‘/bin’ WITH:

```
curl -sSfL https://raw.githubusercontent.com/ovrclk/akash/master/godownloader.sh | sh
```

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

## Download the Kustomization Configuration
```
curl -s -o kustomization.yaml https://raw.githubusercontent.com/ovrclk/akash/master/_docs/examples/provider/kustomization.yaml
```

## Configure the Node:

### Download the Genesis and Sync with Seed Nodes

#### Fetch released Genesis into akaskd's config directory

```
curl -s curl https://raw.githubusercontent.com/ovrclk/net/master/latest/genesis.json > ~/.akashd/config/genesis.json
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
akashctl tx provider create ~/.akashd/config/provider.yaml --from TeamName --fees 5000akash --node "tcp://rpc.akashtest.net:26657"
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

## Configure provider services client

```
cat <<EOF > client-config.txt
node=$AKASHCTL_NODE
chain-id=$AKASHCTL_CHAIN_ID
EOF
```

## Configure provider services
```
cat <<EOF > provider-config.txt
ingress-static-hosts=true
ingress-domain=$PROVIDER_DOMAIN
EOF
```

## Configure Provider gateway endpoint

This will configure the kubernetes ingress to point to your provider.

```
cat <<EOF > gateway-host.yaml
- op: replace
  path: /spec/rules/0/host
  value: provider.$PROVIDER_DOMAIN
EOF
```

## Export Keys
```
echo "password" > key-pass.txt
(cat key-pass.txt; cat key-pass.txt) | ./bin/akashctl keys export provider 2> key.txt
```

## View kubernetes configuration
```
kubectl kustomize .
```

## Configure Akash Kubernetes CRDs
```
kubectl apply -f https://raw.githubusercontent.com/ovrclk/akash/master/pkg/apis/akash.network/v1/crd.yaml
```

## Install kubernetes configuration
```
kubectl kustomize . | kubectl apply -f-
```

## Check status of provider
```
./bin/akashctl provider status --provider "$(./bin/akashctl keys show provider -a)"
```



***