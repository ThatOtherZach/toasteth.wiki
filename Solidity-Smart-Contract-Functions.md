# Solidity Smart Contract Functions
## Introduction
What follows is a function by function breakdown of the solidity smart contact created for the ToastETH project. For the full smart contact see here: URL_TBD. Please note this is a generic breakdown intended for usage of the smart contract, more more in-depth breakdowns please read the official Solidity Documentations (v0.4.18). If you are looking for the server side javascript, the code that controls the toaster, see here: URL_TBD.

## Variables
* **`creator`** The creator of the smart contact. This is required to set the owner address. The creator address is set to the address that deployed the smart contract.
* **`owner`** The Ethereum address owner of the owner. This is the address that is given permission to change the cost per block (cbp) as well as change the owner address. Funds sent to the smart contract as payments will be redirected to this address automatically.
* **`cpb`** The Cost Per Block in Wei units. This is used to determine the toasting fee for using the smart contract. 
* **`nxttime`** The block number when the next toast event can happen. This is set by the smart contract automatically.
* **`timer`** This is the number of blocks paid for as determined by the smart contract.
* **`toaststat`** A true or false status that is set when the smart contract runs its logic. This is used to prevent "Double Toast Attacks".

## Events
* **`event toasting(. . .)`** This event is triggered on a successful toast payment to the smart contract. This event will appear in the public blockchain and is used to determine if the toaster is on or off by the hardware.

## Modifiers 
* **`payment`** Ensures that the ether value sent to the smart contract is more than the cost per block (cpb) specified in the smart contract. Failure to meet this requirement will result in a reverted transaction.
* **`Creator`** Ensures that the address interacting with a function with this modifier must be the creator address. Failure to meet this requirement will result in a failed execution transaction.
* **`Owner`** Ensures that the address interacting with a function with this modifier must be the owner address. If no owner address has been set, this modifier allows the _`Creator`_ address to act as the Owner address.

## Functions

### toast()
The main toasting function. With each run the function will first check _`checktoast()`_ before returning. The if statement checks to see if the _`toaststat`_ is true and if the _`nxttime`_ variable is greater than the current network defined block number. Should this evaluate to true, the transaction will be reverted and no funds will be spent by the sender other than the gas (see Ethereum concept of gas and smart contracts) required to run the contract to this point.

The following else statement, should the above evaluate to false, lets the contract run as indented as the check for active toasting has been passed. The following then happens:
* `toaststat` Is set to true.
* `timer` Is set to the number of blocks paid for by the sender.
* `nxttime` Is set to the block number when the toaster can be used again.
* `owner.transfer` Sends the payment to the _`owner`_ address.
* `toasting(. . .)` Event is created with the _`toaststat`_, _`timer`_, and _`nxttime`_ variables which is then broadcast to the network.

### checktoast()
This internal function is used to determine the state of the toaster and must be checked each time the _`toast()`_ function is called on. The function simply if the current block number is greater than the _`nxttime`_ variable. If so, that means that the toaster is no longer toasting and therefore _`toaststat`_ is false. The else statement below takes care of the reverse of the if statement, where since the current block number is not greater than the _`nxttime`_ variable, that means the toaster is still toasting and is not available for use. Once this function has been passed the _`toast()`_ will proceed as it requires an updated _`toaststat`_ to make sure the toaster can be used.

### ()
This is a fallback function that is used to catch transactions sent to the smart contract without any transaction input data. For example If Bob sends 1 ETH to the toaster smart contract but didn't specify the "_`toast()`_" function in his transaction data, he would inadvertently donate 1 ETH to the smart contract. However because this fallback is included, Bob's transaction is passed on to the "_`toast()`_" function anyway and the smart contract will run as normal.

### getInfo()
This is a callable function used to pull readable data from the smart contract easily. When called on it will return the _`timer`_ and _`nxttime`_ variables.

### setowner()
This function can only be used by the _`creator`_ address. An address must be passed along when used, the address specified will be set as the _`owner`_ address. Please note that this will divert any future ether to the new owner address. Changing owners should only be done if the device is changing owners in real life.

### cost()
This function can only be used by the _`owner`_ address. A unit value must be passed along when used and the units must be in Wei. This is used to set the cost per block (cbp) that is in turn used to determine how many blocks/time is granted to the user. See the _`cpb`_ variable for more information.

### kill()
Here there be dragons. This function, if called on by the _`creator`_ address will destroy the smart contract and send any funds held in the smart contract to the _`owner`_ address. Once completed, the smart contract will be no longer be usable. While no funds are ever held in the smart contract, this was added as a method of last resort should the proverbial excrement hit the fan. The funds are send to the owner address as to prevent and or discourage the contract creator from pulling a fast one. In the event that the smart contract is destroyed it is important that end users are notified as they could potential send ether to a dead address with no recourse.