### `fromInteger(num)`

##### Description
Method that allows you convert integer id into ip address.   
Entered number must be from **0** to **4294967295** to get correct ip address.

##### Contract
**`Parameters`**:
 * `num: number` — integer id of ip address.  
   
**`Return`**:
 * `ip: string`   

##### Exceptions
**`Invalide input type!`**:  
* entered argument is not a number.   

**`Invalide number entered!`**:  
* entered number is not correct.

##### Usage
```js
ipv4.fromInteger(2071690107);   // '123.123.123.123'
ipv4.fromInteger(0);            // '0.0.0.0'
ipv4.fromInteger(4294967295);   // '255.255.255.255'
ipv4.fromInteger(16909060);     // '1.2.3.4'
ipv4.fromInteger(1);            // '0.0.0.1'
ipv4.fromInteger(16777216);     // '1.0.0.0'

ipv4.fromInteger(-1);           // Error: Invalide number entered!
ipv4.fromInteger(12345678900);  // Error: Invalide number entered!
ipv4.fromInteger([1690854600]); // Error: Invalide number entered!
ipv4.fromInteger(true);         // Error: Invalide number entered!
```
* Is used in other methods.
