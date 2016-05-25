We parse any package.json.

When we're done parsing it, we return this javascript object, that can then be handled by other components.

## Return Format

Javascript object with:

* Keys are docker images to use
* Value is an array of the modules that use that key

```javascript
{  mongo : [mongo, mongoose],
  redis: [redis], }
```