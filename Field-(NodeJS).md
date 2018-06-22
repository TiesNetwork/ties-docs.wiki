Field object represent database typed field.
In Ties.DB field can contain name, [[type|Field type]] and either value or field hash. If you don't specify the field in [[RecollectionRequest]], the field hash may be returned instead of field value.

## Creating field

```javascript
let field = new Field(name, type, values);
```

### Arguments
* `name` - name of the field
* `type` - [[type|Field type]] of the field
* `values` - an object with one or more keys:
```javascript
values = {
    binaryValue: Buffer, //The binary value of the field
    value: mixed, //Javascript typed value of the field
    hash: Buffer //Hash of the field
}
```

If some of the keys are absent in `values` they will be recreated from specified keys on demand.

***

## Getting name of the field

```javascript
let name = field.getName();
```

Gets name of the field

***

## Getting value of the field

```javascript
let value = field.getValue();
```

Gets js-typed value of the field

***

## Getting binary value of the field

```javascript
let value = field.getBinaryValue();
```

Gets binary representation of the field value

***

## Getting field hash

```javascript
let value = field.getHash();
```

Gets hash of the field

***

## Setting field value

```javascript
field.setValue(value);
```

Sets new value of the field

***

## Setting field value

```javascript
field.setValue(value);
```

Sets new value of the field

***

## Setting field binary value

```javascript
field.setBinaryValue(valueBuffer);
```

Sets new value of the field using its binary representation