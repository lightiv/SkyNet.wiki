# Create the Validator node

#### To create the validator, you need to have some uakt tokens

Join our [Riot](https://riot.im/app/#/room/#akashnet:matrix.org) group and request some tokens there by sharing address of your validator key created above.

#### Setup Anti-Spam DoS Attacks

Edit the ~/.akashd/config/app.toml file in order to enable the anti spam mechanism and reject incoming transactions with less than the minimum gas prices:

`nano ~/.akashd/config/app.toml`

In the file that opens, edit the "minimum-gas-prices ="

`minimum-gas-prices = ""`

#### Become a Validator

Check your uakt balance with your address:

`akashctl query account akash****************************`

#### To create your validator, just use the following command

##### DO NOT use more uakt than you have


> akashctl tx staking create-validator \  
>   --amount=9000000uakt \  
>   --pubkey=$(akashd tendermint show-validator) \  
>   --moniker="<Team.Name>" \  
>   --chain-id=centauri \  
>   --commission-rate="0.10" \  
>   --commission-max-rate="0.20" \  
>   --commission-max-change-rate="0.01" \  
>   --min-self-delegation="1" \  
>   --gas="auto" \  
>   --from=<Team.Name>

Enter you Keyring passphrase:.  You will receive the following output:

> `gas estimate: 126228  
> `{  
>   `"chain_id": "<CURRENT",  
>   `"account_number": "213722",  
>   `"sequence": "1",  
>   `"fee": {  
>     "amount": [],  
>     "gas": "126228"  
>   },  
>   "msgs": [  
>     {  
>       "type": "cosmos-sdk/MsgCreateValidator",  
>       "value": {  
>         "description": {  
>           "moniker": "<TeamName",  
>           "identity": "",  
>           "website": "",  
>           "security_contact": "",  
>           "details": ""  
>         },  
>         "commission": {  
>           "rate": "0.100000000000000000",  
>           "max_rate": "0.200000000000000000",  
>           "max_change_rate": "0.010000000000000000"  
>         },  
>         "min_self_delegation": "1",  
>         "delegator_address": "akash1******************************v7h",  
>         "validator_address": "akashvaloper1z************************************a",  
>         "pubkey": "akashvalconspub1z*************************************************v",  
>         "value": {  
>           "denom": "uakt",  
>           "amount": "9000000"  
>         }  
>       }  
>     }  
>   ],  
>   "memo": ""  
> }

Confirm transaction before signing and broadcasting [y/N]: `y'

Enter your Keyring passphrase and your your should see the following output:

> {
>   "height": "0",
>   "txhash": "F7B51999CCBE4A036896D834DF20D0016CDF605A8A7DE0C7942950C3FD92B590",
>   "raw_log": "[]"
> }









