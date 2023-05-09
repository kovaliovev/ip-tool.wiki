# All `IPv4` functionality

## Property structures

### `addressClasses`
Object that contains first bits of ip address as a key, and corresponding class of ip network as a value.
> firstBits: addressClass
```js
addressClasses = {
      0:    'A',
      10:   'B',
      110:  'C',
      1110: 'D',
      1111: 'E',
    };
```
Can be used to obtain class of ip address by binary form of address.
***
### `privateNetworks`
Object that contains addresses of private ip networks as key, and their description as value.
> networkAddress: description
```js
privateNetworks = {
      '10.0.0.0/8':     'local communications',
      '172.16.0.0/12':  'local communications',
      '192.168.0.0/16': 'local communications',
      '100.64.0.0/10':  'shared address space',
      '192.0.0.0/24':   'IETF protocol assignments',
      '198.18.0.0/15':  'benchmark testing',
    };
```
Can be used to check if ip address is private.
***
## Validation
### `isValide()`
### `isBinaryValide()`
### `isMaskValide()`
### `isPrefixValide()`
### `isNetworkValide()`
### `isPrivate()`
### `isNetworkIncludes()`

## Converting
### `parseNetwork()`
### `toArray()`
### `fromArray()`
### `toInteger()`
### `fromInteger()`
### `toBinary()`
### `maskToBinary()`
### `fromBinary()`
### `maskToPrefix()`
### `maskFromPrefix()`
### `wildcardMaskFromPrefix()`

## Getting info
### `getNetworkAddress()`
### `getNetworkBroadcastAddress()`
### `getClass()`
### `getHostsCount()`
### `getNetworkUsableHostRange()`
### `getNetworkInfo()`

## Subnetting
### `splitNetworkInHalf()`
### `networkSubnet()`