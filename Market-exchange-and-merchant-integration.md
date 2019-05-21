Here are several ways for integration of your market exchange with EDC Blockchain:
1) our witness_node+cli_wallet are located on your side (if high load is expected);
2) only cli_wallet is located on your side and communicates with witness_node which is on our side;
3) you use our receive-service (if low load is expected);

First of all you need to decide which of these ways you will use.
**In first case** you must [build and run binaries](https://github.com/EDCBlockchain/blockchain/wiki/Build-&-run). Only after that you can use API of your own [witness_node](https://github.com/EDCBlockchain/blockchain/wiki/witness_node-API) and/or [cli_wallet](https://github.com/EDCBlockchain/blockchain/wiki/cli_wallet-API).

**In second case** you can use only [cli_wallet API](https://github.com/EDCBlockchain/blockchain/wiki/cli_wallet-API) connected to our witness_node. It takes a bit of RAM, but not as convenient as in the first case. Contact our technical support for additional information. In any case you must build binaries firstly too.

[The third case](#third-case) assumes that you must make requests to our receive-service. First of all you need contact our technical support for receiving unique _token_ and give them a private-key of your EDC trading-account. Private key is needed in order for automated transfers from service-accounts (your account is a registrar for them) to yours. Service account looks like an address, for example: edchyjph79r590i77kqny8e081xkel6gre.

Parameters and logic.

{token}: the unique token issued by us, you will use it in requests to our receive-service, it should be known only to us and you.

{exchange-account}: your account (substitute your own), for example, 'market-exchange'

{address}: address for refill, for example, 'edcb5eeeo7b1atyl3znpp8wjg9dfw80qre'

{hook-url}: any of your address for receiving response from us, for example 'http://market-hook.com'

{user-account}: any user login, for example 'user1'

---

Creating an address:

```bash
curl -X POST -H "Content-type: application/json" -d '{"account": "{exchange-account}", "hook":"{hook-url}"}' 
'https://receive.blockchain.mn/new-account/{token}'
```
where {hook-url}: any of your url to which we will send POST-request when the user refills account. Parameters we pass to {hook-url}:

- id;

- address;

- amount;

- asset;

After sending 'new-account' API request, you will receive {address}, which can be given to the user for refill. Every time there is a refill to this address, the funds will be redirected to your {exchange-account} with a request to your {hook-url}, so that you can perform the necessary operations on the exchange.

---

Getting the history of the address, example:

```bash
https://receive.blockchain.mn/history/{token}/{address}
```
---

To withdraw coins from your account to any other, we need a private_key of your {exchange-account}.

You can see it by logging into wallet.blockchain.mn:

``` bash
settings (gear icon on top) -> account -> Private key
```
There will be a "Secret Key (WIF - Wallet Import Format)"
you can give it to us and after our feedback you can use it like this:

```bash
curl -X POST -H "Content-type: application/json" -d '{"to":"{user-account}","amount":"{amount}","asset":"EDC"}' 
'https://receive.blockchain.mn/transfer/{token}'
```


