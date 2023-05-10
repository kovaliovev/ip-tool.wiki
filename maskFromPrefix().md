### `maskFromPrefix(prefix, isWildcard)`

##### Description
Method that allows you convert ip prefix to **subnet **or **wildcard mask**.   
Ip prefix **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))

##### Contract
**`Parameters`**:
 * `prefix: string` — ip prefix to convert.   
 * `isWildcard: boolean` — flag: 
    * if `true`, result will be **wildcard mask**;  
    * if `false`, result will be **subnet mask**;  

**`Return`**:
 * `mask: string` — subnet or wildcard mask.

##### Exceptions
**`Invalide prefix entered!`**:  
* entered argument is not a correct ip prefix.   

##### Usage
```js
ipv4.maskfromPrefix(0, false); // '0.0.0.0'
ipv4.maskfromPrefix(0, true); // '255.255.255.255'
ipv4.maskfromPrefix(32, false); // '255.255.255.255'
ipv4.maskfromPrefix(32, true); // '0.0.0.0'
ipv4.maskfromPrefix(1, false); // '128.0.0.0'
ipv4.maskfromPrefix(1, true); // '127.255.255.255'
ipv4.maskfromPrefix(14, false); // '255.252.0.0'
ipv4.maskfromPrefix(14, true); // '0.3.255.255'
ipv4.maskfromPrefix(27, false); // '255.255.255.224'
ipv4.maskfromPrefix(27, true); // '0.0.0.31'

ipv4.maskfromPrefix(-1, false); // Error: Invalide prefix entered!
ipv4.maskfromPrefix(35, true); // Error: Invalide prefix entered!
ipv4.maskfromPrefix('16', false); // Error: Invalide prefix entered!
ipv4.maskfromPrefix([10], true); // Error: Invalide prefix entered!
ipv4.maskfromPrefix('UKRAINE', true); // Error: Invalide prefix entered!

// PAY ATTENTION!!!
// if you call method with only `prefix` argument, subnet mask will be returned
ipv4.maskfromPrefix(12); // '255.240.0.0'
```
* Is used in other methods.
