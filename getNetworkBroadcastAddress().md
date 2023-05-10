### `getNetworkBroadcastAddress(network)`

##### Description
Method that allows you get broadcast address of ip network.   
Ip network **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))

##### Contract
**`Parameters`**:
 * `network: string` — ip network.   

**`Return`**:
 * `broadcastAddress: string` — broadcast address of network.

##### Exceptions
**`Invalide ip network!`**:  
* entered argument is not a correct ip network.   

##### Usage
```js
ipv4.getNetworkBroadcastAddress('37.73.144.0/23');         // '37.73.145.255'
ipv4.getNetworkBroadcastAddress('222.33.32.0/19');         // '222.33.63.255'
ipv4.getNetworkBroadcastAddress('220.0.0.0/6');            // '223.255.255.255'
ipv4.getNetworkBroadcastAddress('222.33.44.8/30');         // '222.33.44.11'
ipv4.getNetworkBroadcastAddress('255.255.255.255/32');     // '255.255.255.255'
ipv4.getNetworkBroadcastAddress('0.0.0.0/0');              // '255.255.255.255'
ipv4.getNetworkBroadcastAddress('30.124.95.120/31');       // '30.124.95.121'

ipv4.getNetworkBroadcastAddress('30.124.95.119/31');       // Error: Invalide ip network!
ipv4.getNetworkBroadcastAddress('e.r.r.o.r.s.t.r.i.n.g');  // Error: Invalide ip network!
ipv4.getNetworkBroadcastAddress(['30.124.95.120', '/31']); // Error: Invalide ip network!
```
* Is used in [`getNetworkInfo()`](https://github.com/kovaliovev/ip-tool/wiki/getNetworkInfo()) method.
