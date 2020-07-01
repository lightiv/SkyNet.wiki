By Paul D. Lovette (SkyNet) | June 30, 2020

Phase 2 of the Akashian Challenge started at 9 AM on Monday, June 29, 2020.  

![Akash Challenge Phase 2](https://github.com/lightiv/SkyNet/blob/master/Akash%20Phase%202%20Challenge.png) 


Jack Zampolin issued the first testnet orders:

 ![First Orders](https://github.com/lightiv/SkyNet/blob/master/Akash%20Phase%202a%20Challenge.png)

Leading up to the big day was a lot of preparation by the Akash team and by the participants.

Users including SkyNet began preparing over the weekend for the start of the next phase.  Preparation included:

Setting up a (Provider) Full Node to run provider daemon and connect to the testnet via P2P.  User also had the lightweight option of bid for orders via RPC

Those participating as Providers on the network had to configure and send their provider.yaml file to the network.  This was tricky in that the document set is far from complete as this is a testnet.  Documentation that is more user friendly is promised.  In reality there is lots of documentation but know where to find it and how to apply it is still a challenge.  Despite this, Akash has not left participants to fend for themselves.  Chief Technology Officer, Adam Bozanich and VP of Product, Jack Zampolin are in the trenches helping the participants by providing configuration guidance.  For example, Adam provided the following link, which has a wealth of information for providers:  https://github.com/ovrclk/akash/tree/master/_docs/examples/provider.

One of the first big concerns by participants was how to configure properly their provider.yaml file to be able to win bids.  To my embarrassment, I have yet to figure it out.  To date I have yet to win a bid.  I do know that you must have a region specified in the file.    The region is important because if it is not configured you will not be able to bid on an order that has specified a region.  Per Jack Zampolin, the offer price is important also.  I hope to give it a fresh go in the next day or so.

We have had community members such as Chinezu | Easy 2 stake to step up and provide network resource for the community to use.  He has provide the following connection points for user to access:

rpc.akash.easy2stake.com:26697
lcd.akash.easy2stake.com:1317

Mid-afternoon around two o’clock I noticed on my full note that the workload went from a 5 to 10% utilization to 40%.  Additionally, I started running into error messages when running scripts.  Others started noticing also.  Also, Chinezu | Easy 2 stake nodes crashed overnight but he got the rpc, seed, lcd back up.  While I was so focused on getting my Provider configured properly to win bids I realized I had a Sentry server and it was having the same type of issue:

Jun 30 14:32:54 ubuntu akashd[23319]: net/http.HandlerFunc.ServeHTTP(0xc000cd86f0, 0x1773fe0, 0xc000172380, 0xc00434c000)
Jun 30 14:32:54 ubuntu akashd[23319]:         /opt/hostedtoolcache/go/1.14.4/x64/src/net/http/server.go:2012 +0x44

I would be remised if do not send a special thank you to Adam Bozanich who worked that first night to the point of exhaustion.  He also, spun up new Sentry servers over the course of the evening.  

Day 2 and it was noted that Chinezu | Easy 2 stake’s rpc node was ahead of Akash’s sentry-1 node.  As a result of investigating this it was determined that some nodes were on an old chain and or the wrong version of the Akash node.  

Jack Zampolin reported around 9:30 AM PDT that they were updating peers and seeds for those running full nodes.  

At 9:40 AM PDT orders were stopped and everyone was assured that their stats for the challenge would not be lost.  

Ultimately at 10:10 AM the chain was shutdown so that a review of the network configuration could be completed and update the p2p and RPC access points.  This was expected to take several hours but the team was read to restart the chain around 11 AM PDT and it would be using v0.7.3 and ‘testnet’ blockchain.

At 11:24 AM PDT the network had been taken offline for a restart with new connection details.

At 2:30 PM PDT the word came down that the network woul be restarting with new communications and new docs.  Phase 2 scoring was paused from 10 AM PDT today until 10 AM PDT.  User running full nodes, me, would need to perform a ‘unsafe-reset-all and pull the new genesis file.

New connection detail can be found here:  https://docs.akash.network/akashian/phase2-network

New Genesis file can be found here: https://github.com/ovrclk/net/tree/master/latest/

At 3:30 Michael Gushansky release the official announcement:

UPDATE: 

Akashians, high traffic on the Phase 2 network caused a transaction completion issue and P2P inconsistencies. We stopped the order flow at 10AM PST and restarted the network from a new genesis. 

Don't worry--we're still scoring the data from the last couple of days. Order flow will begin again tomorrow at 10AM PST. Please update to v0.7.4, which contains minor upgrades to the order mechanics. 

Note: there are updated addresses from which orders are originating. There is also a new chain id testnet-v2 

Check the docs for more info: https://docs.akash.network/akashian/phase2-network

In summary thing are going very well and the testnet is serving its purpose to provide necessary performance data related to the Decentralized Exchange (DEX) and to identify any configuration issue as identified above and corrected.

22 user had captured approximately 3555 lease before the network shutdown.

Tomorrow is a new day and the challenge rolls on.  I will keep you up to date with a blow by blow.  I will get my node reset and give the provider setup another.  I wish are the participant the best of luck and look forward to seeing you at the end.