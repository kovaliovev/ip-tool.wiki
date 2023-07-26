### `toShort(ip)`

##### Description
Method that allows you convert ipv6 address to short(compressed) form.   
Ipv6 address **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv6-documentation#validation))

##### Contract
**`Parameters`**:
 * `ip: string` — ipv6 address to convert.  

**`Return`**:
 * `compressedIp: string` — short form of ipv6 address.

##### Exceptions
**`Invalide ip address!`**:  
* entered argument is not a correct ipv6 address.

##### Usage
```js
ipv6.toShort('0000:0000:0000:0000:0000:0000:0000:0000'); // '::'
ipv6.toShort('0000:0000:0000:0000:0000:0000:0000:aFf1'); // 'aff1::'
ipv6.toShort('7759:f8bf:2d23:7be9:25fb:adab:b6b5:b7a9'); // '7759:f8bf:2d23:7be9:25fb:adab:b6b5:b7a9'
ipv6.toShort('::');                                      // '::'
ipv6.toShort('7759:0000:0000:7be9:0000:0000:0000:b7a9'); // '7759:0:0:7be9::b7a9'
ipv6.toShort('0000:f8bf:0000:7be9:00:adab:000:b7a9');    // '::f8bf:0:7be9:0:adab:0:b7a9'

ipv6.toShort('7759:f8bf:2d23:7be9:25fb:adab:b6b5:');     // Error: Invalide ip address!
```