### `isValide(ip)`
##### Description
Method that allows you to check the correctness of the ip address.  
Correct ip address must be a **string** in format: `X.X.X.X`, where `X` is a number from **0** to **255**.
##### Contract
**`Parameters`**:
 * `ip` — value, that will be checked.  

**`Return`**:
* `true`/`false`   
##### Usage
```js
ipv4.isValide('0.0.0.0');           // true
ipv4.isValide('255.255.255.255');   // true
ipv4.isValide('128.64.255.32');     // true
ipv4.isValide('0.0.0.100');         // true
ipv4.isValide('69.69.69.69');       // true

ipv4.isValide(22);                  // false
ipv4.isValide(['128.64.255.32']);   // false
ipv4.isValide({ '128.64.255.32' }); // false
ipv4.isValide('256.128.64.32');     // false
ipv4.isValide('10.0.0.0.1');        // false
ipv4.isValide('my-ip-address');     // false
ipv4.isValide('255.0.34');          // false
```
* Is used in almost all other methods.
