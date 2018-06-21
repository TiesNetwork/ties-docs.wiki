You communicate to a Ties.DB node with Connection object.

## Creating a connection object
```javascript
let c = new Connection();
```

## Connecting to Ties.DB node
```javascript
await c.connect('ws://<node address>:<port>');
```
Ties.DB protocol uses WebSocket at transport layer. So you should pass ws:// schema as `connect` argument.

## Insert or modify records
```javascript
let response = await c.modify(records, pk);
```

`records` - array of Record objects
`pk` - Buffer, containing the user's private key

You can pass several records in modification request. The records can insert or update rows. Since each request should be signed you need to pass your private key in `pk` argument.

## Retrieve records
```javascript
let response = await c.retrieve(tql, pk);
```

`tql` - TQL query
`pk` - Buffer, containing the user's private key

You can retrieve records with TQL query. Since each request should be signed you need to pass your private key in `pk` argument

## Closing connection
```javascript
c.close()
```