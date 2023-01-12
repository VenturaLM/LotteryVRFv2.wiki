## What is LotteryVRFv2?
LotteryVRFv2 is a sample of a lottery "Dapp" builded on a EVM blockchain using [Chainlink's Verifiable Random Function (VRF)](https://docs.chain.link/vrf/v2/introduction). The project holds a [lottery smart contract](https://github.com/VenturaLM/LotteryVRFv2/blob/dev/web3/contracts/Lottery.sol) that manages all the functionalities of the game on-chain:

1. Purchase of tickets.
2. Players' adresses storage.
    - See the amount of tickets given a player.
    - See the address of a player given a ticket id.
    - See the ids of the owned tickets given an address.
3. Select a winner randomly.
4. Pay to the winner the entire or a percentage of the jackpot (Depends on the deployer).
5. Restart a new lottery edition when the last one had ended.
6. Request an history of the previous loto editions given a lottery id.


## Why VRF?
The aim of VRF is to generate verifiable randomness. Due to the deterministic features of blockchain it is impossible to generate secure pseudo-randomness. Thus, rely on Chainlink's oracles to generate it seems interesting, as well as secure.