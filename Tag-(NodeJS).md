`Tag` is an utility class to represent [[Ties.DB EBML|Ties.DB protocol]] structure. The EBML structures can be returned in response to requests.

## Creating Tag
```javascript
let tag = new Tag(propertiesOrName);
```

### Arguments
* `propertiesOrName` - if it is `string` then it should be name of the tag to be created. The name should be valid for [[Ties.DB EBML schema|Ties.DB protocol]]. Otherwise it can be an object with the following keys:
```javascript
{
    name: string, //Name of the tag from the Ties.DB EBML schema
    value: mixed,  //Javascript typed value of the tag
    data: Buffer  //binary representation of the value
}
```

`name` is obligatory, `value` and `data` are optional.

***

## Getting subtags

```javascript
let child = tag.getChild(name);
```

Gets one immediate child of the tag with the specified name

### Arguments
* `name` - name of the subtag to get

### Returns
`Tag` or null if not found

***

## Getting array of subtags

```javascript
let children = tag.getChildren(name);
```

Gets all immediate children of the tag with the specified name

### Arguments
* `name` - name of the subtags to get

### Returns
Array of `Tag`. The array will be empty if not found

***

## Adding child tags

```javascript
tag.addChild(name, value);
tag.addChild(tag);
```

Adds new child to the tag

### Arguments
* `name` - name of the subtag to add. Should be valid Ties.DB EBML schema name.
* `value` - value of the subtag
* `tab` - a Tag object to add as a subtag


