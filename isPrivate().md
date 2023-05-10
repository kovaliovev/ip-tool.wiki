### `isPrivate(ip)`

##### Description
Method that allows you to check if ip address is private (if private network includes ip address).  
List of private ip networks is in [`privateNetworks`](https://github.com/kovaliovev/ip-tool/wiki/privateNetworks) object.  
Ip address **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))

##### Contract
**`Parameters`**:
 * `ip: string` — address, that will be checked.  

**`Return`**:
* `true`/`false`   

##### Exceptions

**`Invalide ip address!`**:  
* entered argument is not a correct ip address.

##### Usage
```js
ipv4.isPrivate('10.34.28.220'); // true
ipv4.isPrivate('172.19.130.0'); // true
ipv4.isPrivate('192.168.255.253'); // true
ipv4.isPrivate('100.66.66.66'); // true
ipv4.isPrivate('192.0.0.169'); // true
ipv4.isPrivate('198.19.198.19'); // true

ipv4.isPrivate('198.20.198.19'); // false
ipv4.isPrivate('196.0.0.1'); // false
ipv4.isPrivate('69.69.69.69'); // false

ipv4.isPrivate('ip.add.re.ss'); // Error: Invalide ip address!
```
* Is used in [`getNetworkInfo()`](https://github.com/kovaliovev/ip-tool/wiki/getNetworkInfo()) method.
