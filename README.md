# SHA256.js

> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

A simple SHA-256 hash function for JavaScript ES modules that supports UTF-8 encoding for browsers and Deno. It uses the [Web Crypto API](https://developer.mozilla.org/ja/docs/Web/API/Web_Crypto_API), but cannot be used on non-SSL and non-Chrome environments.

## Features
- Supports UTF-8 encoding
- Uses the Web Crypto API for efficient hashing
- Simple and lightweight API

## Usage

To use the SHA-256 hash function, import the `SHA256` object and call the `digest` method:

```js
import { SHA256 } from "https://code4fukui.github.io/SHA256/SHA256.js";

console.log(await SHA256.digest("Message to hash"));
/*
Uint8Array(32) [
  241, 170,  69, 176, 245, 246, 112,  52,
  104, 249, 185, 188,  43, 152, 116, 212,
  250, 107,   0,  26,  23,  13,  15,  19,
   42, 165, 162, 109,   0, 208, 199, 229
]
*/
```

## Alternatives

The following alternatives are available for other platforms:

- **Node.js**: [js-sha256](https://www.npmjs.com/package/js-sha256)
- **C#**: [SHA256 class](https://docs.microsoft.com/ja-jp/dotnet/api/system.security.cryptography.sha256?view=net-6.0)
- **Python3**: [hashlib](https://docs.python.org/ja/3/library/hashlib.html)
- **Ruby**: [SHA256 class](https://docs.ruby-lang.org/ja/latest/class/OpenSSL=3a=3aDigest=3a=3aSHA256.html)
- **PHP**: [hash](https://www.php.net/manual/ja/function.hash.php)

## License

MIT License — see [LICENSE](LICENSE).