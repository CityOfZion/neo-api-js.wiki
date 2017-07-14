# Overview
AntChain REST API Service provides a quick and easy way for applications to check for public information about a blockchain including wallet balance. The same information can be found by navigating directly to the website.

The endpoint for this service is located at `http://www.antchain.org/api`. There is also a Test Net version at `http://testnet.antchain.org/api`.

##### Example

```js
var antChain = neo.antChain('http://www.antchain.org/api');

antChain.getAddressBalance();
```