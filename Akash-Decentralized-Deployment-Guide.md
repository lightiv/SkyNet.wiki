![SkyNet | Validators](http://skynet.paullovette.com/wp-content/uploads/2021/03/SkyNet-Full-Logo-1500x500-Twitter-Cover.png)

## SkyNet's Deployment Cheet Sheet for deploying to the Akash Decentralized Cloud platform

### Setup the Deployment Environment
You will need to do this step every time you close and re-open your terminal window

```
AKASH_NODE=http://135.181.60.250:26657
AKASH_CHAIN_ID=akashnet-2
AKASH_ACCOUNT_ADDRESS=<YOUR_AKASH_WALLET_ADDRESS_YOU_WILL_FUND_THE_DEPLOYMENT_WITH>
AKASH_KEYRING_BACKEND=os
AKASH_KEY_NAME=skynet-tehp9
```

## Verify Settings:

```echo $AKASH_NODE $AKASH_CHAIN_ID $AKASH_KEYRING_BACKEND```  

Output:  

```http://135.181.60.250:26657/ akashnet-2 os```  


```echo $AKASH_KEY_NAME```  

Output:

```<YOUR_KEY_NAME>```  

Check Funding Address  

```
export AKASH_ACCOUNT_ADDRESS="$(akash keys show $AKASH_KEY_NAME -a)"

echo $AKASH_ACCOUNT_ADDRESS
```  

Output:

```<Akash address for funding the deployment>```  

## Check Your Funding AccountHhas Sufficient Balance 
You must have at least 5 AKT to fund a deployment.  This will be escrowed to pay per block for the deployment.  Do not forget to deposit more for long running deployments.

```akash query bank balances --node $AKASH_NODE $AKASH_ACCOUNT_ADDRESS```  

Output:

```  
balances:
- amount: "93000637"
  denom: uakt
pagination:
  next_key: null
  total: "0"
``` 

## Create The Actual Deployment Yaml File To Be Deployed

Ok so there is more to it than what I showing you here. Visit [Akash's Awesome Akash](https://github.com/ovrclk/awesome-akash) examples of deployments

The following deploy.yml file will deploy an Akash RPC/API node
---
version: "2.0"  
  
services:  
  akash:  
    image: tombeynon/akash-archive-node:v0.0.6  
    env:  
      - AKASH_MONIKER=skynet  
      #- AKASH_PRUNING=nothing  
      #- AKASH_MINIMUM_GAS_PRICES=0.025uakt  
      #- AKASH_NETWORK=mainnet  
      #- AKASH_SEEDS=http://127.0.0.1,http://8.8.8,8  
      #- BOOTSTRAP=1  
      #- SNAPSHOT_URL=http://rpc01-skynet.paullovette.com/akash/akashnet-2_2021-04-29.tar  
      #- AKASH_RPC_LADDR=tcp://0.0.0.0:26657  
      #- AKASH_FASTSYNC_VERSION=v2  
      #- AKASH_STATESYNC_ENABLED=true  
      #- AKASH_STATE_SYNC_SNAPSHOT_INTERVAL=500  
    expose:  
      - port: 8080  
        as: 80  
        to:  
          - global: true  
      - port: 26656  
        to:  
          - global: true  
      - port: 26657  
        to:  
          - global: true  
      - port: 1317  
        to:  
          - global: true  
      - port: 9090  
        to:  
          - global: true  
  
profiles:  
  compute:  
    akash:  
      resources:  
        cpu:  
          units: 1  
        memory:  
          size: 2Gi  
        storage:  
          size: 128Gi  
  placement:  
    dcloud:  
      attributes:  
        host: akash  
      signedBy:  
        anyOf:  
          - akash1365yvmc4s7awdyj3n2sav7xfx76adc6dnmlx63  
      pricing:  
        akash:  
          denom: uakt  
          amount: 5000  
  
deployment:  
  akash:  
    dcloud:  
      profile: akash  
      count: 1  
```  

## Create the Deployment

### From this point we will be executing commands with the akash executible

First we need to create our deployment certificate.

To create a deployment, a certificate must first be created. To do this, run:

**:warning:** certificate needs to be created only once per account and can be used across all deployments.

```  
akash tx cert create client --chain-id $AKASH_CHAIN_ID --keyring-backend $AKASH_KEYRING_BACKEND --from $AKASH_KEY_NAME --node $AKASH_NODE --fees 5000uakt
```  

NOTE: You only create this once.  It is stored on your local PC in the ~/.akash/<$AKASH_ACCOUNT_ADDRESS>.pem.  Copy this certificate to any machine you will deploy from.

