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

[Deployment Yaml ](https://github.com/lightiv/akash-archive-node/blob/master/deploy.yml)  

## Create the Deployment

### From this point we will be executing commands with the akash executible

First we need to create our deployment certificate.

To create a deployment, a certificate must first be created. To do this, run:

**:warning:** certificate needs to be created only once per account and can be used across all deployments.

```  
akash tx cert create client --chain-id $AKASH_CHAIN_ID --keyring-backend $AKASH_KEYRING_BACKEND --from $AKASH_KEY_NAME --node $AKASH_NODE --fees 5000uakt
```  

NOTE: You only create this once.  It is stored on your local PC in the ~/.akash/<$AKASH_ACCOUNT_ADDRESS>.pem.  Copy this certificate to any machine you will deploy from.


***

## Deploy Request for Providers to bid to Host Application
```  
akash tx deployment create deploy.yml --from $AKASH_KEY_NAME --node $AKASH_NODE --chain-id $AKASH_CHAIN_ID --fees 5000uakt -y
```  

The above will create the actual deployment request on the Akash DeCloud.  With the resulting output you need to capture the DSEQ, OSEQ and GSEQ.  Add them to the following variables:
```  
AKASH_DSEQ=440665
AKASH_OSEQ=1
AKASH_GSEQ=1
``` 

The second most important thing is to know how to close a deployment.  This command closes the deployment and releases any escrowed AKT back to your funding account and prevents tokens form being sent to the provider that was hosting the deployment.

## Close a Deployment:
```  
akash tx deployment close --dseq $AKASH_DSEQ \
 --fees 5000uakt \
 --from $AKASH_KEY_NAME \
 --owner $AKASH_ACCOUNT_ADDRESS  \
 --chain-id $AKASH_CHAIN_ID \
 --node http://akt-rpc01.paullovette.com:32048 -y
```
## View the Deployment:  
```  
akash query deployment get -o text --owner $AKASH_ACCOUNT_ADDRESS --node $AKASH_NODE --dseq $AKASH_DSEQ  
```  
## Verify order Creation:  
```  
akash query market order get -o text --node $AKASH_NODE --owner $AKASH_ACCOUNT_ADDRESS --dseq $AKASH_DSEQ --oseq $AKASH_OSEQ --gseq $AKASH_GSEQ 
```  

## View Bids:  

View Provider bids to host your deployment  
``` 
akash query market bid list --owner=$AKASH_ACCOUNT_ADDRESS --node $AKASH_NODE --dseq $AKASH_DSEQ -o text  
```  

Select a provider from the listed BIDs and assign the Provider/Owner address to the following:  
```  
AKASH_PROVIDER=<PROVIDER_ADDRESS>  
```  

Verify Setting:  
```  
echo $AKASH_PROVIDER  
```  

Output:  
```  
<PROVIDER_ADDRESS>  
```  

## Create Your Lease:  
Now that you have created the deployment and selected a Provider to host your deployment you need to create a lease. I think of this as the contract between the Provider and the Tenant  

```  
akash tx market lease create --chain-id $AKASH_CHAIN_ID \  
  --node $AKASH_NODE --owner $AKASH_ACCOUNT_ADDRESS \  
  --dseq $AKASH_DSEQ --gseq $AKASH_GSEQ --oseq $AKASH_OSEQ \  
  --provider $AKASH_PROVIDER --from $AKASH_KEY_NAME --fees 5000uakt   
```  
The above will produce a large output.

## View the Lease  
```
akash query market lease list --owner $AKASH_ACCOUNT_ADDRESS --node $AKASH_NODE --dseq $AKASH_DSEQ -o text 
```

## Upload the Manifest:  
```  
akash provider send-manifest deploy.yml --node $AKASH_NODE --dseq $AKASH_DSEQ --provider $AKASH_PROVIDER --home ~/.akash --from $AKASH_KEY_NAME
```  
there will be no output
