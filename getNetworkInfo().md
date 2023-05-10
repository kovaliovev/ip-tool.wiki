### `getNetworkInfo(network)`

##### Description
Method that allows you get full information about ip network.  
Ip network **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))

##### Contract
**`Parameters`**:
 * `network: string` — ip network.  

**`Return`**:
* `{`  
      `address: string,`  
      `binaryAddress: string,`  
      `prefix: number,`  
      `mask: string,`  
      `binaryMask: string,`  
      `wildcardMask: string,`  
      `networkClass: string,`  
      `integerId: number,`  
      `totalHosts: number,`  
      `firstHostAddress: string,`  
      `lastHostAddress: string,`  
      `broadcastAddress: string,`  
      `isPrivate: boolean,`  
   `}` — object with all information.

##### Exceptions

**`Invalide ip network!`**:  
* entered argument is not a correct ip network.

##### Usage
```js
ipv4.getNetworkInfo('10.0.0.0/8');
// {
//   address: '10.0.0.0',
//   binaryAddress: '00001010.00000000.00000000.00000000',
//   prefix: 8,
//   mask: '255.0.0.0',
//   binaryMask: '11111111.00000000.00000000.00000000',
//   wildcardMask: '0.255.255.255',
//   networkClass: 'A',
//   integerId: 167772160,
//   totalHosts: 16777216,
//   firstHostAddress: '10.0.0.1',
//   lastHostAddress: '10.255.255.254',
//   broadcastAddress: '10.255.255.255',
//   isPrivate: true,
// }

ipv4.getNetworkInfo('192.64.0.0/16');
// {
//   address: '192.64.0.0',
//   binaryAddress: '11000000.01000000.00000000.00000000',
//   prefix: 16,
//   mask: '255.255.0.0',
//   binaryMask: '11111111.11111111.00000000.00000000',
//   wildcardMask: '0.0.255.255',
//   networkClass: 'C',
//   integerId: 3225419776,
//   totalHosts: 65536,
//   firstHostAddress: '192.64.0.1',
//   lastHostAddress: '192.64.255.254',
//   broadcastAddress: '192.64.255.255',
//   isPrivate: false,
//  },

ipv4.getNetworkInfo('222.67.30.32/29');
// {
//   address: '222.67.30.32',
//   binaryAddress: '11011110.01000011.00011110.00100000',
//   prefix: 29,
//   mask: '255.255.255.248',
//   binaryMask: '11111111.11111111.11111111.11111000',
//   wildcardMask: '0.0.0.7',
//   networkClass: 'C',
//   integerId: 3728940576,
//   totalHosts: 8,
//   firstHostAddress: '222.67.30.33',
//   lastHostAddress: '222.67.30.38',
//   broadcastAddress: '222.67.30.39',
//   isPrivate: false,
// },

ipv4.getNetworkInfo('198.19.0.0/15'); // Error: Invalide ip network!
```