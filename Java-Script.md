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
    <td> Merge 2 arrars (don't remove duplication)</td>
    <td>

```javascript
const newArray = [...array01, ...array02];
```
</td>
</tr>

<tr>
    <td> 04</td>
    <td> Merge 2 arrars (remove duplication)</td>
    <td>

```javascript
const newArray = [new Set([...array01, ...array02])];
```
</td>
</tr>
</table>