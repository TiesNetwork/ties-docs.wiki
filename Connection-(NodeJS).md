You communicate to a Ties.DB node with Connection object.

## Creating a connection object
```javascript
let c = new Connection();
```

## Connecting to Ties.DB node
```javascript
await c.connect('ws://<node address>:<port>');
```
Ties.DB protocol uses WebSocket at transport layer. So you should pass `ws://` schema as `connect` argument.

## Insert or modify records
```javascript
let response = await c.modify(records, pk);
```
### Arguments
* `records` - array of [Record](https://github.com/TiesNetwork/ties-docs/wiki/Record-(NodeJS)) objects
* `pk` - Buffer, containing the user's private key

### Returns
`Tag` object containing response in Ties.DB EBML format. It is either `ModificationResponse` or `Error` tag.

You can pass several records in modification request. The records can insert or update rows. Since each request should be signed you need to pass your private key in `pk` argument.

## Retrieve records
```javascript
let response = await c.recollect(tiql, pk);
```
### Arguments
* `tiql` - TiQL query
* `pk` - Buffer, containing the user's private key

### Returns
`Tag` object containing response in Ties.DB EBML format. It is either `RecollectionResponse` or `Error` tag.

You can retrieve records with TiQL query. Since each request should be signed you need to pass your private key in `pk` argument

## Closing connection
```javascript
c.close()
```