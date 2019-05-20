After starting your witness_node you can connect to it by wss. For example, if your node started with "--rpc-endpoint=127.0.0.1:5909" then (for our samples we are using 'wscat' utility):

`wscat -c ws://127.0.0.1:5909`

Then you have to make 'login' procedure without parameters:

`> {"method":"call","params":[1,"login",["",""]],"id":1}`

`< {"id":1,"result":true}`

Remember returned 'id:1', it can be different.

Witness_node uses two levels of api: 'history' and 'database'. Each of them has its own set of api's.

So, if we need to use api 'get_full_accounts' (for example) then:

`> {"method":"call","params":[1,"database",[]],"id":2}`

`< {"id":2,"result":2}`

Send it only once for all next api's of 'database' level and remember returned '"id":2' value.
Our next request should be:

`> {"method":"call","params":[2,"get_full_accounts",[["test30"],true]],"id":11}`

`< {"id":11,"result":[["test30",{"account":{"id":"1.2.837958","membership_expiration_date":"1969-12-31T23:59:59","registrar":"1.2.837958","referrer":"1.2.18", ... }`

Note about ""id":11" in request. It is your own ID, generated for you purposes and it will be always returned by witness_node.

Examples of additional the most useful commands of 'database' level:

`{"method":"call","params":[2,"set_subscribe_callback",[10,true]],"id":10}`

`{"method":"call","params":[2,"get_full_accounts",[["test30"],true]],"id":11}`

`{"method":"call","params":[0,"get_account_by_name",["test30"]],"id":1}`

`{"method":"call","params":[0,"get_account_balances",["1.2.18",["1.3.1"]]],"id":1}`

Full list of witness_node 'database' api-commands is available [here](https://github.com/EDCBlockchain/blockchain/blob/master/libraries/app/include/graphene/app/database_api.hpp#L659)









Full list of witness_node 'history' api-commands is available [here](https://github.com/EDCBlockchain/blockchain/blob/master/libraries/app/include/graphene/app/api.hpp#L362)




