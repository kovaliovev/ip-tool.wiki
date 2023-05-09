### `addressClasses`
##### Description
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
##### Usage
* Can be used to obtain class of ip address by binary form of address.
* Is used in [`getClass()`](...) method.