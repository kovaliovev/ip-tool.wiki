### `isPrefixValide(prefix)`

##### Description
Method that allows you to check the correctness of the ip prefix.  
Correct ip prefix must be a **number** from **0** to **32**.  

##### Contract
**`Parameters`**:
 * `prefix` — value, that will be checked.  

**`Return`**:
* `true`/`false`   

##### Usage
```js
ipv4.isPrefixValide(0);    // true
ipv4.isPrefixValide(32);   // true
ipv4.isPrefixValide(17);   // true
ipv4.isPrefixValide(1);    // true

ipv4.isPrefixValide(-1);   // false
ipv4.isPrefixValide(33);   // false
ipv4.isPrefixValide(64);   // false
ipv4.isPrefixValide('12'); // false
ipv4.isPrefixValide([12]); // false
```
* Is used in other methods.
