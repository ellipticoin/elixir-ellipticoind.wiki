The Ellipticoin state contains all contract code and contract state for both system and user contracts in a key-value store.

### Contract State

Keys in the Ellipticoin state corresponding to contract state are constructed as follows:


|32 bytes: Address|32 bytes: Contract Name|1-64 bytes: Contract Key|
--------------------|--------------------------|-------------------

#### Address

Addresses are the user's [Ed25519](https://ed25519.cr.yp.to/) [public key](https://en.wikipedia.org/wiki/Key_(cryptography)). One special address is the system address at address `0x00000000000000000000000000000000`. All system contracts are deployed to under the system contracts including the `BaseToken` contract which is keeps track of user balances which are used to pay for contract deployment and executions.

### Contract Name

The name of the contract encoded as as string utf8 bytes right padded with zeros for a length of 32 bytes. For example the contract named: “BaseToken” encodes to the following hex value: `0x42617365546f6b656e` that’s then right padded with 23 zeros to make it 32 bytes in length:

`0x42617365546f6b656e0000000000000000000000000000000000000000000000`

#### Contract Key 

User contracts can interact with their own state with two methods `read` and `write`.`read` takes a string of bytes and returns the corresponding `value`. `write` takes a `key` and `value` and sets the `value` of the `key` in the state. If contract reads from and empty state value it returns a empty string of bytes. If a  contract tries to read from a key longer than the maximum allowed length (31 bytes) an exception is thrown.
 
### Contract code 

Contract code is stored at the root contract key:

|32 bytes: Address|32 bytes: Contract Name|1-64 bytes: Contract Key|
--------------------|--------------------------|-------------------


