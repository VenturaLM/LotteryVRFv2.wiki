## Features
This section describes the main features of the two parts of the SC: (1) the lottery and (2) the VRFv2.

### Lottery features
A lottery comes indexed by `_lotteryId`, which represents the id of the edition. Due to type of the variable (`uint256`), the SC is capable of managing until $2^{256} - 2$ lottery editions [^1], sequentially. Once the current loto had ended the SC keep within the blockchain storage the respective data, keeping accessible using the reading functionalities.

#### Reading

1. `_lotteryHistory(uint256 lotteryId)`: to get the winner of a previus edition.

```
    >> _lotteryHistory(1)
    0x5B38Da6a701c568545dCfcB03FcB875f56beddC4
```

2. `ticketAmountByLotteryIdAndAddress(uint256 lotteryId, address owner)`: to get the amount of tickets given an address in a certain edition.

```
    >> ticketAmountByLotteryIdAndAddress(1, 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4)
    6
```

3. `ticketOwnershipByLotteryIdAndTicketId(uint256 lotteryId, uint256 ticketId)`: to get the owner's adress of a ticket in a certain edition.

```
    >> ticketOwnershipByLotteryIdAndTicketId(1, 13)
    0x5B38Da6a701c568545dCfcB03FcB875f56beddC4
```

4. `ticketByLotteryIdAndAddress(uint256 lotteryId, address owner)`: to list the tickets given an address in a certain edition.

```
    >> ticketByLotteryIdAndAddress(1, 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4)
    [1, 2, 3, 5, 8, 13]
```

5. `_isPaused`: `boolean` variable that tells you wether the mint is paused or not.
6. `_lotteryId`: `uint256` id of the lottery edition.

#### Writing


### VRFv2 features


### Other features

1. `getLINKBalance()` returns the contract's LINK balance. Although it is not compulsory to have this function in order to make VRFv2 works, it may be useful to top up the subscription.

```
    >> getLINKBalance()
    1000000000000000000 // 1 LINK.
```

Other functionalities can be found inherited from the following [Chainlink contract repository](https://github.com/smartcontractkit/chainlink):
- [VRFConsumerBaseV2.sol](https://github.com/smartcontractkit/chainlink/blob/develop/contracts/src/v0.8/VRFConsumerBaseV2.sol)
- [ConfirmedOwner.sol](https://github.com/smartcontractkit/chainlink/blob/develop/contracts/src/v0.8/ConfirmedOwner.sol)
- [VRFCoordinatorV2Interface.sol](https://github.com/smartcontractkit/chainlink/blob/develop/contracts/src/v0.8/interfaces/VRFCoordinatorV2Interface.sol)
- [LinkTokenInterface.sol](https://github.com/smartcontractkit/chainlink/blob/develop/contracts/src/v0.8/interfaces/LinkTokenInterface.sol)

---

[^1]: The reason of $2^{256} - 2$ is that the first lottery index is not 0, but it is 1.