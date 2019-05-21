Here are several ways for integration of your market exchange with EDC Blockchain:
1) our witness_node+cli_wallet are located on your side (if high load is expected);
2) only cli_wallet is located on your side and communicates with witness_node which is on our side;
3) you use our receive-service (if low load is expected);

First of all you need to decide which of these ways you will use.
**In first case** you must [build and run binaries](https://github.com/EDCBlockchain/blockchain/wiki/Build-&-run). Only after that you can use API of your own [witness_node](https://github.com/EDCBlockchain/blockchain/wiki/witness_node-API) and/or [cli_wallet](https://github.com/EDCBlockchain/blockchain/wiki/cli_wallet-API).

**In second case** you can use only [cli_wallet API](https://github.com/EDCBlockchain/blockchain/wiki/cli_wallet-API) connected to our witness_node. It takes a bit of RAM, but not as convenient as in the first case. Contact our technical support for additional information. In any case you must build binaries firstly too.

[The third case](#third-case) assumes that you must make requests to our receive-service. First of all you need contact our technical support for receiving unique _token_ and give them a private-key of your EDC trading-account. Private key is needed in order for automated transfers from service-accounts (your account is a registrar for them) to yours. Service account looks like an address, for example: edchyjph79r590i77kqny8e081xkel6gre.



