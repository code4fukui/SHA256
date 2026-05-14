# SHA256.js

ブラウザおよびDeno向けの、UTF-8エンコーディングをサポートするJavaScript ESモジュール用のシンプルなSHA-256ハッシュ関数です。[Web Crypto API](https://developer.mozilla.org/ja/docs/Web/API/Web_Crypto_API)を使用していますが、非SSL環境および非Chrome環境では使用できません。

## 特徴
- UTF-8エンコーディングのサポート
- 効率的なハッシュ計算にWeb Crypto APIを使用
- シンプルで軽量なAPI

## 使い方

SHA-256ハッシュ関数を使用するには、`SHA256`オブジェクトをインポートし、`digest`メソッドを呼び出します。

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

## 代替手段

他のプラットフォームでは、以下の代替手段が利用可能です。

- **Node.js**: [js-sha256](https://www.npmjs.com/package/js-sha256)
- **C#**: [SHA256 クラス](https://docs.microsoft.com/ja-jp/dotnet/api/system.security.cryptography.sha256?view=net-6.0)
- **Python3**: [hashlib](https://docs.python.org/ja/3/library/hashlib.html)
- **Ruby**: [SHA256 クラス](https://docs.ruby-lang.org/ja/latest/class/OpenSSL=3a=3aDigest=3a=3aSHA256.html)
- **PHP**: [hash](https://www.php.net/manual/ja/function.hash.php)

## ライセンス

MIT License — 詳細は [LICENSE](LICENSE) を参照してください。
