## Features
This section describes the main features of the two parts of the SC: the lottery and the VRFv2.

### Lottery features
A lottery comes indexed by `_lotteryId`, which represents the id of the edition. Due to type of the variable (`uint256`), the SC is capable of managing until $2^{256} - 2$ lottery editions [^1], sequentially. Once the current loto had ended the SC keep within the blockchain storage the respective data, keeping accessible using:

1. `_lotteryHistory(uint256 lotteryId)`: to get the winner of a previus edition.
2. `ticketAmountByLotteryIdAndAddress(uint256 lotteryId, address owner)`: to get the amount of tickets given an address in a certain edition.
3. `ticketOwnershipByLotteryIdAndTicketId(uint256 lotteryId, uint256 ticketId)`: to get the owner's adress of a ticket in a certain edition.
4. `ticketByLotteryIdAndAddress(uint256 lotteryId, address owner)`: to list the tickets given an address in a certain edition.

### VRFv2 features


### Other features

---

[^1] The reason of $2^{256} - 2$ is that the first lottery index is not 0, but it is 1.