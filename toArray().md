### `toArray(ip)`

##### Description
Method that allows you convert ip address to array of numbers (address' octets).   
Ip address **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))

##### Contract
**`Parameters`**:
 * `ip: string` — ip address to convert.  

**`Return`**:
 * `[number, number, number, number]`   

##### Exceptions
**`Invalide ip address!`**:  
* entered argument is not a correct ip address.

##### Usage
```js
ipv4.toArray('123.123.123.123');  // [123, 123, 123, 123]
ipv4.toArray('0.0.0.0');          // [0, 0, 0, 0]
ipv4.toArray('255.255.255.255');  // [255, 255, 255, 255]
ipv4.toArray('1.2.3.4');          // [1, 2, 3, 4]
ipv4.toArray('0.0.0.1');          // [0, 0, 0, 1]

ipv4.toArray('111.222.-2.0');     // Error: Invalide ip address!
ipv4.toArray('256.256.256.256');  // Error: Invalide ip address!
ipv4.toArray('10.255.255');       // Error: Invalide ip address!
ipv4.toArray('ten.zero.one.one'); // Error: Invalide ip address!
ipv4.toArray('127.0.0.0.10');     // Error: Invalide ip address!

```
* Is used in other methods.
