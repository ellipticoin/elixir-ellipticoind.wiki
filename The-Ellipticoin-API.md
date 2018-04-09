_The Ellipticoin API runs on top of HTTP._

### Deploy a new contract

Deploys a wasm binary contract to the specified name and address.

`PUT /:address/:contract_name`  
`Body: <WASM binary>`

### Call a state changing contract function

`POST /:address/:contract_name`  
`Body : <cbor hex encoded wasm rpc>`

### Call to a read-only contract function

Read-only contract functions don't update state and therefore don't need to be considered in consesus. These functions are free and should be run by edge nodes.  

`GET /:address/:contract?<cbor hex encoded wasm rpc>`

### Authentication

All state changing methods (POST and PUT requests) must have the following Authorization Header:

`Authorization: Signature <hex encoded public key> <hex encoded signature> <hex encoded nonce>`
