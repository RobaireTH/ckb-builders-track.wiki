# Overview
Hello everyone! This post covers my development progress for the CKB Builders Track over the last month (Weeks 1-4). The focus this month has been on moving from theoretical knowledge of the Cell model to building a tangible dApp.

Here is a breakdown of what was accomplished week by week.
# Weekly Breakdown
## Week One
This week serve as the foundation in my development journey. I got to learn the Nervos architecture. There is no good start than getting to learn the system you will be working with, and the ecosystem as a whole. I got to learn how the Nervos CKB coompares to other blockchains model, and how well fashioned after the Bitcoin's Proof-of-Work model it is and why that is instead of the Proof-of-Stake models. To even learn how the transactions work (consumption of a non-empty cell and creation of a new cell), I ran the on-click transactions in the ```ckb-academy``` and even on the ```ccc-playground```. 
## Week Two
I focused more on writing or say exploding sample scripts here. I was able to learn how to write minimal scripts and also gain further knowledge of scripting concepts like the 'always-success' and 'always-failure' scripts and why they matter in unspendable cells. I ran into major roadblocks here but I was able to solve them, thanks to ```RetricSu```. This troubleshooting also counts to my development. I also was able to help someone solve a related problem days later, haha. Even bugs kick some sense into one. I did most of the environment setting up in this week.
## Week Three 
To be sincere, I didn't know I was reading intermediate level stuff. I was just hung on the ```less is more``` blog ```xuejie.space```. I went blog after blog. I enjoyed the read and only consulted the handbook just after. But, since I was able to get a good hang of it, I gave writing a minimal script a shot. I exploded the sample scripts on the [docs](https://docs.nervos.org/docs/script/intro-to-script) to modules and ran the devnet to send some more transactions, witnessing the process. I also did the same thing with ```ckb-cli``` after ```@eval-exec``` helped me spot the miss in my build in the [issue](https://github.com/nervosnetwork/ckb-cli/issues/660) I opened. 
## Week Four
Upon understanding the UDTs(sUDT/xUDT) and (DOBs), I focused on building a dApp as a part of my mini projects during the program and to wrap the month with the knowledge I have gained so far. So I started building a Proof-of-Presence protocol (ckb-pop) and its reference dApp.I hooked the CCC wallet connector successfully and, I was able to get things moving. Though, I hit yet another roadblock. My disk space was used up. I think that would be from when I was installing just every package chatGPT asked me to install to solve the installation issues earlier. You can find the build so far [here](ckb-pop.vercel.app) and the repo [here](github.com/robaireth/ckb-pop)
# Next Steps
For the upcoming month, my plan is to:
1. Clean up the project structure (contracts vs scripts).
2. Expand the ckb-pop logic beyond the current ```event-anchor``` and ```dob-badge``` scripts.
3. Sort out my disk space issues so I can properly test the backend helpers.
4. Just maybe, make it possible to interact with ```ckb-pop``` from the CLI. This will be helpful a lot. Running and testing without a referenced dApp.
