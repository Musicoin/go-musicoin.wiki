#Be Advised
This is a brand new blockchain with a very low difficulty. As such, there is a chance you could "work ahead" and de-synchronize your client from the blockchain. If this happens, you will need to restart geth in order to force it to re-synchronize and catch up with the network.

##GPU Mining
After thorough testing, the maximum hashrate one can achieve on their client without error is 31 MH/s. This means it is inadvisable to use multiple GPU's until a difficulty retarget allows for slower share submits. Providing more hashrate than 31 MH/s can lead to instantly mining a new block when it is generated, which causes another block to generate, but puts you ahead of the peers on the network and causes the client to de-synchronize if you mine that block before the peers on the network catch up.

##Pool Mining
As stated above, the maximum hashrate that can be sustained by an individual client is 31 MH/s. This means if you organize or participate in a pool, it is imperative to keep the hashrate below that value until after a difficulty re-target. Failure to do so could de-synchronize the node from the blockchain and cause everyone using that node to lose work.

##Renting Hashpower
Many have asked about the potential to rent hashpower in order to more effectively mine this coin. We leave the choice to do so at your discretion, but please keep in mind that if you rent more hashpower than the blockchain can currently handle, your rented miner may be de-synchronized from the blockchain, causing you to lose money and time. We will not be responsible for any loss, monetary or otherwise, that stems from this decision.