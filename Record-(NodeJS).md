Record is the class to represent a database record.

***

## Creating record
```javascript
let record = new Record(tablespace, table);
```

Creates empty record from `tablespace` and `table`

### Arguments
* `tablespace` - name of the record tablespace
* `table` - name of the record table

***

## Adding field
```javascript
record.putField(field);
```

Put field value to record
### Arguments
* `field` - [[Field|Field (NodeJS)]] object

***

## Adding field by binary value

```javascript
record.putValue(name, value, type);
```
Puts field value using its binary representation

### Arguments
* `name` - name of the field
* `value` - Buffer object (binary value)
* `type` - [[type|Field types]] of the field

***

## Bulk adding fields

```javascript
record.putFields(fields, types);
```
Puts several field values at once

### Arguments
* `fields` - an object with keys - field names and values - field values
* `types` - an object with keys - field names and values - the corresponding field [[type|Field types]]


***

## Adding field by value

```javascript
record.putValue(name, value, type);
```
Puts field value using its binary representation

### Arguments
* `name` - name of the field
* `value` - the field value
* `type` - [[type|Field types]] of the field

## Adding hash of the field

```javascript
record.putHash(name, hash, type);
```
Puts field hash into record. When field is not changed it is possible to supply its hash instead of the value.

### Arguments
* `name` - name of the field
* `hash` - Buffer object containing field hash
* `type` - [[type|Field types]] of the field

***

## Getting field value

```javascript
let field = record.getField(name);
```
Gets field with the specified `name` from the record

### Arguments
* `name` - name of the field

### Returns
[[Field|Field (NodeJS)]] or null

***

## Getting all fields

```javascript
let fields = record.fields;
```
Gets and object with keys - field names and values - [[Field|Field (NodeJS)]] objects

### Returns
object with keys - field names and values - [[Field|Field (NodeJS)]] objects
