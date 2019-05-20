Where are several ways for integration of your market exchange with EDC Blockchain:
1) our witness_node+cli_wallet are located on your side (if high load is expected);
2) only cli_wallet is located on your side and communicates with witness_node which is on our side;
3) you use our receive-service (if low load is expected);

First of all you need to decide which of these ways you will use.
In first case you must [build and run binaries](https://github.com/EDCBlockchain/blockchain/wiki/Build-&-run). Only after that you can use API of your own [witness_node](https://github.com/EDCBlockchain/blockchain/wiki/witness_node-API) and/or [cli_wallet](https://github.com/EDCBlockchain/blockchain/wiki/cli_wallet-API).