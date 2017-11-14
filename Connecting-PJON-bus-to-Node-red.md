This is a kind of hack but it works fine and gives some flexibility regarding the application layer. This example explains how to connect PJON serial devices to Node-Red. 

Stack: 
1. Redis server as a pub/sub communication broker
2. proxy program utulizing PJON-python to interface with Redis and PJON-enabled micro over serial (e.g. Arduino connected over USB). Code example is here: https://gist.github.com/Girgitt/e490ff6d0e2fbcb4a9cf01d9bfb34373
3. Node-red with [node-contrib-redis](https://www.npmjs.com/package/node-red-contrib-redis) node installed

### Receiving from PJON bus:
* Proxy gets PJON message and passes it to Redis over a pub channel 'pjon-python-redis'.
* Node-red redis client picks up the message which is a dictionary {'sender_id','receiver_id','payload_length','payload'..}

### Sending to PJON bus:
* Node-red redis client sends JSON message to pub channel 'pjon-python-redis' wiith sender_id set to the same ID as used for the pjon_redis_mock client in the proxy conde.
* When to PJON-python redis client gets a message sent with its own sender id it forwards it to PJON-python serial client which passes it to microcontroller over USB/serial.

You can run multiple proxy programs connected to the same Redis server. Depending on the sender_id from the message sent to Redis a proper proxy client will pass the message to PJON-python serial client. Lets suppose you have two micros you want to communicate with:

Arduino(id=101) --<usb>-- proxy[PJON-python serial(id=100) <-> PJON-python redis(id=100)] --<pub/sub>-- Node-red Redis client

Arduino(id=201) --<usb>-- proxy[PJON-python serial(id=200) <-> PJON-python redis(id=200)] --<pub/sub>-- Node-red Redis client

to send payload to node 101 the JSON dict passed to redis should have sender_id set to 100 and receiver id set to 101

to send payload to node 201 the JSON dict passed to redis should have sender_id set to 200 and receiver id set to 201