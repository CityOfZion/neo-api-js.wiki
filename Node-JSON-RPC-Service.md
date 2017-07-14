# Overview
Node JSON-RPC Service provides all the methods from AntChain service as well as the capability of making secure requests. These secure methods include opening a Wallet, claiming ANC, managing contracts or any other actions that expose private information or require digital signing.

##### Example

```js
var node = neo.node('https://seed8.antshares.org:10331');

node.getBlockCount();
```