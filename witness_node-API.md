After starting your witness_node you can connect to it by wss. For example, if your node started with "--rpc-endpoint=127.0.0.1:5909" then (for our samples we are using 'wscat' utility):

`wscat -c ws://127.0.0.1:5909`

Then make 'login' procedure without parameters:

`> {"method":"call","params":[1,"login",["",""]],"id":1}`




