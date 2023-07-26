### `isValide(ip)`
##### Description
Method that allows you to check the correctness of the ipv6 address.  
[What is a correct ipv6 address?](https://en.wikipedia.org/wiki/IPv6_address)
##### Contract
**`Parameters`**:
 * `ip` — value, that will be checked.  

**`Return`**:
* `true`/`false`   
##### Usage
```js
ipv6.isValide('::');                                      // true
ipv6.isValide('FFff:ffFF:fFFf:FfFf:fFfF:FffF:FFFF:ffff'); // true
ipv6.isValide('::f8bf:2d23:7be9:25fb:adab:b6b5:b7a9');    // true
ipv6.isValide('f::0');                                    // true
ipv6.isValide('000::');                                   // true

ipv6.isValide(420);                                       // false
ipv6.isValide(':::');                                     // false
ipv6.isValide('ffff:0000::0000::ffff:ffff');              // false
ipv6.isValide('fffa:aaaf');                               // false
ipv6.isValide('10.0.0.1');                                // false
ipv6.isValide('my-ip-address');                           // false
ipv6.isValide('timur::shemsedinov');                      // false
```
* Is used in almost all other methods.
