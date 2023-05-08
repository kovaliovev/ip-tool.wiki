# Welcome to the ip-tool wiki!
All documentation and information about library is collected here :)

## To install the library:
### git
```shell
git clone https://github.com/kovaliovev/ip-tool.git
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

* **step 3:** use classes methods and of course [let us know your comments and wishes!](https://github.com/kovaliovev/ip-tool/discussions)
```js
while(ipv4.isValide('123.45.6.7')) {
  console.log('Wow! I am so cool!');
}
```