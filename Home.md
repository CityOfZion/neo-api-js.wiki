## Welcome to the NEO-API-JS Wiki!

The neo-api-js library contains a collection of methods for interacting with the NEO Network. 

There are two service endpoints available `node` and `antChain`. The `node` service refers to a full Neo Node that stores a copy of the entire blockchain. The `antChain` service refers to the AntChain API service located at `http://www.antchain.org/api`. There is also a Test Net version at `http://testnet.antchain.org/api`

The AntChain service provides a quick and easy way for applications to check for public information about a blockchain including wallet balance. The same information can be found by navigating directly to the website. In order to execute one of the secure methods, applications need to authenticate and communicate directly with a Neo Node. These methods include opening a Wallet, claiming ANC, managing contracts or any other actions that expose private information or require signing.