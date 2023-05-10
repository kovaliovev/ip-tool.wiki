### `networkSubnet(network, subnetsRequiredHostsCount)`

##### Description
Method that implements subnetting.  
Ip network **must be correct**. ([see validation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation#validation))  
**Number of required hosts must be smaller than number of total hosts in entered network.**

##### Contract
**`Parameters`**:
 * `network: string` — ip network.  
 * `subnetsRequiredHostsCount: number[]` — array that contains counts of hosts in required subnets.  

**`Return`**:
* `(string: number){}` — object with **subnets** as `keys`, and their **total number of addresses** as `values`.

##### Exceptions

**`Invalide ip network!`**:  
* entered `network` argument is not a correct ip network.  

**`Invalide input type!`**:  
* `subnetsRequiredHostsCount` is not an array.  

**`Invalide array entered!`**:  
* `subnetsRequiredHostsCount` is empty.  

**`Invalide type of hosts count!`**:  
* `subnetsRequiredHostsCount`'s element is not a number.  

**`Invalide hosts count entered!`**:  
* `subnetsRequiredHostsCount`'s element is not a correct number of usable hosts.  

**`Too many required hosts for this network!`**:  
* network has not enough ip addresses.  

##### Usage
```js
ipv4.networkSubnet('10.0.0.0/8', [999999, 2323, 5, 23, 86, 111, 9, 232, 4, 2, 3]);
// {
//   '10.0.0.0/12': 1048576,
//   '10.16.0.0/20': 4096,
//   '10.16.16.0/29': 8,
//   '10.16.16.8/27': 32,
//   '10.16.16.40/25': 128,
//   '10.16.16.168/25': 128,
//   '10.16.17.40/28': 16,
//   '10.16.17.56/24': 256,
//   '10.16.18.56/29': 8,
//   '10.16.18.64/30': 4,
//   '10.16.18.68/29': 8,
// }

ipv4.networkSubnet(['196.25.30.0/24', [1, 2, 4, 6, 8, 14, 16, 30, 32, 62]]);
// {
//   '196.25.30.0/30': 4,
//   '196.25.30.4/30': 4,
//   '196.25.30.8/29': 8,
//   '196.25.30.16/29': 8,
//   '196.25.30.24/28': 16,
//   '196.25.30.40/28': 16,
//   '196.25.30.56/27': 32,
//   '196.25.30.88/27': 32,
//   '196.25.30.120/26': 64,
//   '196.25.30.184/26': 64,
// }

ipv4.networkSubnet('255.254.0.0/15', [1600, 300, 300, 300, 150, 70, 50, 20, 20, 20, 10, 10]);
// {
//   '255.254.0.0/21': 2048,
//   '255.254.8.0/23': 512,
//   '255.254.10.0/23': 512,
//   '255.254.12.0/23': 512,
//   '255.254.14.0/24': 256,
//   '255.254.15.0/25': 128,
//   '255.254.15.128/26': 64,
//   '255.254.15.192/27': 32,
//   '255.254.15.224/27': 32,
//   '255.254.16.0/27': 32,
//   '255.254.16.32/28': 16,
//   '255.254.16.48/28': 16,
// }

ipv4.networkSubnet('34.67.22.17/16', [20, 20, 10, 10, 5]);          // Error: Invalide ip network!
ipv4.networkSubnet('34.67.0.0/16', '20, 20, 10, 10, 5']);           // Error: Invalide input type!
ipv4.networkSubnet('34.67.0.0/16', [20, 20, 10, '10']);             // Error: Invalide type of hosts count!
ipv4.networkSubnet('34.67.0.0/16', [20, 20, 10, 0]);                // Error: Invalide hosts count entered!
ipv4.networkSubnet('34.67.0.0/16', [9999, 9999, 9999, 9999, 9999]); // Error: Too many required hosts for this network!
ipv4.networkSubnet('34.67.0.0/16', []);                             // Error: Invalide array entered!
```