### `maskToBinary(mask)`

##### Description
Method that allows you convert subnet mask to binary form.   
Subnet mask **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))

##### Contract
**`Parameters`**:
 * `mask: string` — subnet mask to convert.  

**`Return`**:
 * `binaryMask: string` — binary form of subnet mask.

##### Exceptions
**`Invalide subnet mask!`**:  
* entered argument is not a correct subnet mask.   

##### Usage
```js
ipv4.maskToBinary('0.0.0.0');          // '00000000.00000000.00000000.00000000'
ipv4.maskToBinary('255.255.255.255');  // '11111111.11111111.11111111.11111111'
ipv4.maskToBinary('255.255.240.0');    // '11111111.11111111.11110000.00000000'
ipv4.maskToBinary('248.0.0.0');        // '11111000.00000000.00000000.00000000'

ipv4.maskToBinary('255.255.64.0');     // Error: Invalide subnet mask!
ipv4.maskToBinary('20.23.20.13');      // Error: Invalide subnet mask!
ipv4.maskToBinary('255.255.0');        // Error: Invalide subnet mask!
ipv4.maskToBinary('256.0.0.0');        // Error: Invalide subnet mask!
ipv4.maskToBinary('224.0.0.zero');     // Error: Invalide subnet mask!
ipv4.maskToBinary('TimurShemsedinov'); // Error: Invalide subnet mask!
```
* Is used in other methods.
