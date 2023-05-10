### `getClass(ip)`

##### Description
Method that allows you get class of ip address.  
List of ip classes is in [`addressClasses`](https://github.com/kovaliovev/ip-tool/wiki/addressClasses) object.  
Ip address **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))

##### Contract
**`Parameters`**:
 * `ip: string` — ip address.  

**`Return`**:
* `string` — `A`/`B`/`C`/`D`/`E` class.

##### Exceptions

**`Invalide ip address!`**:  
* entered argument is not a correct ip address.

##### Usage
```js
ipv4.getClass('123.123.123.123'); // 'A'
ipv4.getClass('0.0.0.0');         // 'A'
ipv4.getClass('255.255.255.255'); // 'E'
ipv4.getClass('128.45.78.200');   // 'B'
ipv4.getClass('196.66.2.225');    // 'C'
ipv4.getClass('224.44.222.244');  // 'D'

ipv4.getClass('196.64.0');        // Error: Invalide ip address!
ipv4.getClass('10.255.255.256');  // Error: Invalide ip address!
ipv4.getClass('10.0.0.one');      // Error: Invalide ip address!
ipv4.getClass('127.0.0.0.10');    // Error: Invalide ip address!
```
* Is used in `[getNetworkInfo()](https://github.com/kovaliovev/ip-tool/wiki/getNetworkInfo())` method.
