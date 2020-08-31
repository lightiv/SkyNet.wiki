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

## Fund Your Deployment Account:

Create a deployment key
```
./bin/akashctl keys add deploy
```

View your address and use it to fund your deployment account:

```
./bin/akashctl keys show deploy -a
```

You can fund the address at the testnet [faucet](https://akash.vitwit.com/faucet).

Check to make sure your account has been funded:

```
./bin/akashctl query account "$(./bin/akashctl keys show deploy -a)"
```

## Download the Akash SDL file

This file is the deployment request from the tenant
```
curl -s -o deployment.yaml https://raw.githubusercontent.com/ovrclk/akash/master/_docs/examples/provider/deployment.yaml
```

## Customize the SDL file
```
sed -i.bak "s/us-west/us-west-demo-$(whoami)/g" deployment.yaml
```
## Create a Deployment

Note this is the tenant placing an order on the DEX
```
./bin/akashctl tx deployment create deployment.yaml --from deploy
```

## View the Order on the DEX
```
./bin/akashctl query market order list --owner "$(./bin/akashctl keys show deploy -a)"
```

## View DEX bids on the Order
```
./bin/akashctl query market bid list --owner "$(./bin/akashctl keys show deploy -a)"
```

## View Leases
```
./bin/akashctl query market lease list --owner "$(./bin/akashctl keys show deploy -a)"
```

## Capture Deployment Sequence
### note: This can be set when creating the deployment. It defaults to the block height at that time.

```
DSEQ="$(./bin/akashctl query market lease list --owner "$(./bin/akashctl keys show deploy -a)" | jq -r '.[0].id.dseq')"
```

## Send Manifest
```
./bin/akashctl provider send-manifest deployment.yaml --dseq "$DSEQ" --oseq 1 --gseq 1 --owner "$(./bin/akashctl keys show deploy -a)" --provider "$(./bin/akashctl keys show provider -a)"
```

## View Lease Status
```
./bin/akashctl provider lease-status --dseq "$DSEQ" --oseq 1 --gseq 1 --owner "$(./bin/akashctl keys show deploy -a)" --provider "$(./bin/akashctl keys show provider -a)"
```

## View Site
```
./bin/akashctl provider lease-status --dseq "$DSEQ" --oseq 1 --gseq 1 --owner "$(./bin/akashctl keys show deploy -a)" --provider "$(./bin/akashctl keys show provider -a)" | jq -r '.services[0].uris[0]' | \
  while read -r line; do 
    open "http://$line" 
  done
```

## Delete Deployment
```
./bin/akashctl tx deployment close --dseq $DSEQ --from deploy
```

***