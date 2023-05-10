### `subnetMaskToPrefix(mask)`

##### Description
Method that allows you convert subnet mask to ip prefix.   
Subnet mask **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))

##### Contract
**`Parameters`**:
 * `mask: string` — subnet mask to convert.  

**`Return`**:
 * `prefix: number` — ip prefix.

##### Exceptions
**`Invalide subnet mask!`**:  
* entered argument is not a correct subnet mask.   

##### Usage
```js
ipv4.maskToBinary('0.0.0.0');         // 0
ipv4.maskToBinary('255.255.255.255'); // 32
ipv4.maskToBinary('255.252.0.0');     // 14
ipv4.maskToBinary('255.255.255.224'); // 27
ipv4.maskToBinary('128.0.0.0');       // 1

ipv4.maskToBinary('20.23.20.13');     // Error: Invalide subnet mask!
ipv4.maskToBinary('255.255.0');       // Error: Invalide subnet mask!
ipv4.maskToBinary('256.0.0.0');       // Error: Invalide subnet mask!
ipv4.maskToBinary('224.0.0.zero');    // Error: Invalide subnet mask!
ipv4.maskToBinary('0.0.255.255');     // Error: Invalide subnet mask!
```
* Is used in other methods.
