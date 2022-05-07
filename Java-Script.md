# Java Script

<table>
<tr>
    <td> No</td>
    <td> Descriptions</td>
    <td> Examples</td>
</tr>

<tr>
    <td> 01</td>
    <td> Array(length).fill(value)</td>
    <td> Create a array has 4 item with value 0

```javascript
Array(4).fill(0);
```
</td>
</tr>

<tr>
    <td> 02</td>
    <td> import, export, export default</td>
    <td>

```javascript
//index.js
// 👇️ named export
export const num = 20;

// 👇️ default export
export default function sum(a, b) {
  return a + b;
}
```

```javascript
// 👇️ default and named imports
import sum, {num} from './index.js';

console.log(sum(10, 10)); // 👉️ 20
console.log(num); // 👉️ 30
```

Note: 
<li>DON'T use <b>curly braces</b> when importing default export</li>
<li>Use <b>curly braces</b> when importing default export</li>

</td>
</tr>

<tr>
    <td> 03</td>
    <td> Merge 2 arrays (don't remove duplication)</td>
    <td>

```javascript
const newArray = [...array01, ...array02];
```
</td>
</tr>

<tr>
    <td> 04</td>
    <td> Merge 2 arrays (remove duplication)</td>
    <td>

```javascript
const newArray = [new Set([...array01, ...array02])];
```
</td>
</tr>

</tr>

<tr>
    <td> 05</td>
    <td> Convert char to ASCII </td>
    <td>

```javascript
// the first parameter is the index of the string to convert to an ascii code
"A".charCodeAt(0);
//output: 65
```
</td>
</tr>

<tr>
    <td> 06</td>
    <td> Convert ASCII to char</td>
    <td>

```javascript
let ascii = 'a'.charCodeAt(0); // 97
let char = String.fromCharCode(ascii); // 'a'
```
</td>
</tr>

<tr>
    <td> 07</td>
    <td> Map in javascript</td>
    <td>

```javascript
let map = new Map(); //create map with the keyword new and Map
let values = [...map.values()];
let keys = [...map.keys()];
map.put(key, value); //put an entry to map
map.get(key); //get the value of map by key

map.has(key); //return true if the map exists key
map.size; //return the size of map

for(let [key, value] of map.entries()) {
  //list key, value of map
}

const map = new Map([
  ['name', 'Tom'],
  ['country', 'Chile'],
]);

//Convert Map to Object
const obj = Object.fromEntries(map); //{name: 'Tom', country: 'Chile'}

// ✅ Convert Object to Map
const newMap = new Map(Object.entries(obj)); //{'name' => 'Tom', 'country' => 'Chile'}
```
</td>
</tr>

<tr>
    <td> 08</td>
    <td> Create a new dict from a list of object </td>
    <td>

```javascript
const products = [
        { product: 'banana', price: 2 },
        { product: 'mango', price: 1 },
];
const newArr = products.map(x => ({ [x.product]: x.price }));
console.table(newArr) // [{banana: 2}, {mango: 1}];

const newDict = Object.assign({}, ...newArr);
console.table(newDict) // {banana: 2, mango: 1};
```
</td>
</tr>
</table>