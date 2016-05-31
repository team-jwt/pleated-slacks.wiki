We parse any package.json.

When we're done parsing it, we return this javascript object, that can then be handled by other components.

## Return Format

Javascript object with:

* Keys are docker images to use
* Value is a boolean that represents that we have that key. It's kind of redundant.

```javascript
{  mongo : true,
  redis: true, }
```