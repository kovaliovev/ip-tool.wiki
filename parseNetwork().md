### `parseNetwork(network)`

##### Description
Method that allows you to parse ip network into address and prefix.  
Ip network **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))

##### Contract
**`Parameters`**:
 * `network: string` — ip network to parse.  

**`Return`**:
 * `[address: string, prefix: number]`   

##### Exceptions
**`Invalide ip network!`**:  
* entered argument is not a correct ip network.

##### Usage
```js
ipv4.parseNetwork('37.73.144.0/23');       // ['37.73.144.0', 23]
ipv4.parseNetwork('255.89.111.64/26');     // ['255.89.111.64', 26]
ipv4.parseNetwork('242.10.0.0/16');        // ['242.10.0.0', 16]
ipv4.parseNetwork('3.3.3.4/31');           // ['3.3.3.4', 31]
ipv4.parseNetwork('0.0.0.0/0');            // ['0.0.0.0', 0]
ipv4.parseNetwork('255.255.255.255/32');   // ['255.255.255.255', 32]

ipv4.parseNetwork(['37.73.144.0', '/23']); // Error: Invalide ip network!
ipv4.parseNetwork('37.73.144.45/23');      // Error: Invalide ip network!
ipv4.parseNetwork('255.255.255.256/32');   // Error: Invalide ip network!
ipv4.parseNetwork'0.0.0.1/0'();            // Error: Invalide ip network!
```
* Is used in other methods.
