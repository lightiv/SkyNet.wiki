### Note: 
Install your Sentry/Validator on an enterprise class server.  I am using Google Cloud for my Validator and one of my 3 Sentries.

### Config.toml notes:

This tells the node whether to gossip via "peer-exchange reactor" your validator's node address:

For a Validator:  

     ```pex = false```                # This will keep your validator private  
     ```max_open_connections = 3```   # These are for you Sentries only  

For a Sentry:     

     ```pex = true```                 # We want to share these to make the network resilient and connections available  
     ```max_open_connections = 20```   # These connections are for other nodes and 3rd parties such as Exchanges and Wallet providers

For Both:  

     ```private_peer_ids = "<YOUR SENTRY/VALIDATOR TENDERMINT NODE-ID>"


***

We have harden our Linux installation and now we can begin with our installation

### CAUTION:

Not ensuring the following caused my validator and sentry to fail during mainnet 1.  This was generally and unknown issue at the time but I was the unlucky one to run into it.  Thanks to "Simo | AC" the issue was correctly identified.  I recommend Intel Cascade Lake (2019) generation of processor or newer.  

I am using Google Cloud N2 Compute Instance.

### First lets see that we have the needed instruction set:

Check Instruction Set:

```cat /proc/cpuinfo | grep flags```

Should have ```rdseed``` cpu instruction set listed

***

### Firewall Ports:

Outbound:

     Any  

Inbound:  

     SSH (22 or custom port) from your personal IP only  
     P2P (26656) from Anywhere  
     RPC (26657) from Anywhere  