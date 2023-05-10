# Welcome to the ip-tool wiki!
All documentation and information about library is collected here :)
![betterLogo](https://user-images.githubusercontent.com/111194749/236904143-8f705b67-62c7-4426-8ac7-aec02c8e82f0.png)
## To install the library:

_**git**_
```shell
git clone https://github.com/kovaliovev/ip-tool.git
```
_**npm**_
```shell
npm i @kovaliovev/ip-tool
```

## To use capabilities of the library: 
* **step 1:** import required classes `IPv4` / `IPv6`
```js
const { IPv4, IPv6 } = require('ip-tool');
```

* **step 2:** create instances of required classes
```js
const ipv4 = new IPv4();
const ipv6 = new IPv6();
```

* **step 3:** use methods of instances and of course [let us know your comments and wishes!](https://github.com/kovaliovev/ip-tool/discussions)
```js
while(ipv4.isValide('123.45.6.7')) {
  console.log('Wow! I am so cool!');
}
```

## To read documentation:
> For ip version 4
* [`IPv4` documentation](https://github.com/kovaliovev/ip-tool/wiki/IPv4-documentation)
> For ip version 6
* [`IPv6` documentation](https://github.com/kovaliovev/ip-tool/wiki/IPv6-documentation)