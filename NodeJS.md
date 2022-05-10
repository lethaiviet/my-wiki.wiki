## How to create modules in NodeJs

```javascript
//user.js
exports.getName = () => {
    return "viet";
}
```

or

```javascript
//user.js
const getName = () => {
    return "viet";
}

exports.getName = getName;
```

We can call and use it as the code below:

```javascript
//index.js
const user = require('./user.js');

console.log("hello " + user.getName());
```

or use destructuring assignment 

```javascript
//index.js
const {getName} = require('./user.js');

console.log("hello " + getName());
```