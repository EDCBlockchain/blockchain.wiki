It is convenient to use cli_wallet instead of witness_node because of absence of access levels ('history' or 'database').
Cli_wallet allows you to use internal (commands via terminal), ws-rpc or REST interfaces.
For example, if your cli_wallet has started with command like this:

`user@user:~/blockchain$ ./programs/cli_wallet/cli_wallet --server-rpc-endpoint=ws://127.0.0.1:5909 --rpc-endpoint=127.0.0.1:8085 --rpc-http-endpoint=127.0.0.1:8086 --chain-id=979b29912e5546dbf47604692aafc94519f486c56221a5705f0c7f5f294df126 --wallet-file=wallet.json --no-backups`

then you can do your rpc-ws-requests on 8085 port and REST-requests on 8086.

***

Sample of ws-rpc-request to cli_wallet:

`> {"method":"call","params":[0,"suggest_brain_key",[]],"id":1}`

`< {"id":1,"result":{"brain_priv_key":"FEAGUE HOLD SCRAPED LYRE BIGGAH PROSAIC MALTHA ADAUNT ALDEHOL KHANKAH RONDE GYRINID VITIUM DIRT ZOOPERY FUNKY","wif_priv_key":"5KkX3Jj4jyEmuebRtHmtCsmK1ZEeu1kAByrZ9EN3ehHSWqaN1Wa","pub_key":"EDC7p3CUWVK3zdgXP7CvuZPibFCTPXtY7HTNHzNhB88Hco5PvoTMf"}}`

***

Sample of POST-request:

> curl -XPOST -H "Content-type: application/json" -d '{ "jsonrpc": "2.0", "method": "suggest_brain_key", "params": [], "id": 1 }' 'http://127.0.0.1:5901/rpc'

Response:

    {
       "id":1,
       "result":{"brain_priv_key":"DIVERT DISWOOD SCALDIC BETHUMP BEGULF POPPLY BUGDOM VANITY MANDATE DUPLEX UNHULL RISSLE SINGLET WEEDFUL GALANAS QUOTEE","wif_priv_key":"5JsdQQiS5NzQA5Dez5y1iCsHN8fLaRLeMYePoLr7k1WmHyB2n9v","pub_key":"EDC7FYq2djQA4m8QEs6PRoNg9sm5Nyjj3QjKYcE74EFe6wUDgXoMG"}
    }




