## RSA
### 1、生成密钥对
```js
const DLCrypto = require('dl-crypto-util').com.d10ng.crypto;

/**
 * 生成RSA密钥对
 * @param keyFormat KeyFormat 密钥格式，默认PKCS1，另外支持PKCS8
 * @param keyLength Int 密钥长度，默认2048位，可以根据需要调整，建议2048及以上
 * @return Array<String> 公钥和私钥
 */
const keyPair = DLCrypto.generateRSAKeyPair(DLCrypto.KeyFormat.PKCS1, 1024);

console.log("Public Key:", keyPair[0]);
console.log("\n")
console.log("Private Key:", keyPair[1]);
console.log("\n")
```

### 2、公钥加密
```js
const data = '中文消息加密';

/**
 * # RSA公钥加密
 * > RSA加密解密算法支持三种填充模式，分别是NoPadding、OAEP、PKCS1Padding，RSA填充是为了和公钥等长。
 * - OAEP：最优非对称加密填充，英文为：Optimal Asymmetric Encryption Padding，是RSA加密和RSA解密最新最安全的推荐填充模式。当填充模式选择OAEP时，必须选择参数Hash和MGFHash。
 * - PKCS1Padding：随机填充数据模式，每次加密的结果都不一样，是RSA加密和RSA解密使用最为广泛的填充模式。当填充模式选择PKCS1Padding时，无须选择参数Hash和MGFHash。
 * - NoPadding：不填充模式，是RSA加密和RSA解密使用较少的填充模式。当填充模式选择NoPadding时，无须选择参数Hash和MGFHash。
 * @param data String 待加密数据
 * @param publicKey String 公钥
 * @param encryptMode RSAEncryptMode 加密模式，默认RSAEncryptMode.ECB
 * @param fillMode RSAFillMode 填充模式，默认RSAFillMode.PKCS1Padding
 * @param hashAlgorithm HashAlgorithm 哈希算法，默认null
 * @param mgfHashAlgorithm HashAlgorithm MGF哈希算法，默认null
 * @return String 加密后的数据
 */
const encryptedData = DLCrypto.rsaPublicEncrypt(data, keyPair[0]);

// RSA/ECB/OAEPWithSHA-256AndMGF1Padding
// const encryptedData = DLCrypto.rsaPublicEncrypt(data, keyPair[0], DLCrypto.RSAEncryptMode.ECB, DLCrypto.RSAFillMode.OAEP, DLCrypto.HashAlgorithm.SHA256, DLCrypto.MGFHashAlgorithm.SHA1);

console.log("Encrypted Data:", encryptedData);
console.log("\n")
```

### 3、私钥解密
```js
/**
 * # RSA私钥解密
 * > RSA加密解密算法支持三种填充模式，分别是NoPadding、OAEP、PKCS1Padding，RSA填充是为了和公钥等长。
 * - OAEP：最优非对称加密填充，英文为：Optimal Asymmetric Encryption Padding，是RSA加密和RSA解密最新最安全的推荐填充模式。当填充模式选择OAEP时，必须选择参数Hash和MGFHash。
 * - PKCS1Padding：随机填充数据模式，每次加密的结果都不一样，是RSA加密和RSA解密使用最为广泛的填充模式。当填充模式选择PKCS1Padding时，无须选择参数Hash和MGFHash。
 * - NoPadding：不填充模式，是RSA加密和RSA解密使用较少的填充模式。当填充模式选择NoPadding时，无须选择参数Hash和MGFHash。
 * @param data String 待解密数据
 * @param privateKey String 私钥
 * @param encryptMode RSAEncryptMode 加密模式，默认RSAEncryptMode.ECB
 * @param fillMode RSAFillMode 填充模式，默认RSAFillMode.PKCS1Padding
 * @param hashAlgorithm HashAlgorithm 哈希算法，默认null
 * @param mgfHashAlgorithm HashAlgorithm MGF哈希算法，默认null
 * @return String 解密后的数据
 */
const decryptedData = DLCrypto.rsaPrivateDecrypt(encryptedData, keyPair[1]);

// RSA/ECB/OAEPWithSHA-256AndMGF1Padding
// const encryptedData = DLCrypto.rsaPrivateDecrypt(data, keyPair[0], DLCrypto.RSAEncryptMode.ECB, DLCrypto.RSAFillMode.OAEP, DLCrypto.HashAlgorithm.SHA256, DLCrypto.MGFHashAlgorithm.SHA1);

console.log("Decrypted Data:", decryptedData);
```

## AES
### 1、加密
```js
const DLCrypto = require('dl-crypto-util').com.d10ng.crypto;

const data = '1qaz2wsx3edc4rfv';
const key = "1234567812345678"
const iv = "8765432187654321"

/**
 * AES加密
 * @param content String 待加密内容
 * @param aesMode AESMode 工作模式
 * @param fillMode AESFillMode 填充模式
 * @param key String 密钥，只支持字母与数字，密钥长度支持128位、192位、256位，默认128位，输入的密钥长度不足时，会自动在前面补0
 * @param iv String? 向量，只支持字母与数字，最大长度为16位，如果为null或者空则使用密钥并截取前16位
 * @return String
 */
const encryptedData = DLCrypto.aesEncrypt(data, DLCrypto.AESMode.ECB, DLCrypto.AESFillMode.PKCS7Padding, key, iv);
console.log('Encrypted:', encryptedData);
```

### 2、解密
```js
/**
 * AES解密
 * @param content String 待解密内容
 * @param aesMode AESMode 工作模式
 * @param fillMode AESFillMode 填充模式
 * @param key String 密钥，只支持字母与数字，密钥长度支持128位、192位、256位，默认128位，输入的密钥长度不足时，会自动在前面补0
 * @param iv String? 向量，只支持字母与数字，最大长度为16位，如果为null或者空则使用密钥并截取前16位
 * @return String
 */
const decryptedData = DLCrypto.aesDecrypt(encryptedData, DLCrypto.AESMode.ECB, DLCrypto.AESFillMode.PKCS7Padding, key, iv);
console.log('Decrypted:', decryptedData);
```

## Base64
```js
const DLCrypto = require('dl-crypto-util').com.d10ng.crypto;

const content = "1qaz2wsx3edc4rfv";

// Base64编码
const base64Encoded = DLCrypto.encodeBase64(content);
console.log('Base64 encoded:', base64Encoded);

// Base64解码
const base64Decoded = DLCrypto.decodeBase64(base64Encoded);
console.log('Base64 decoded:', base64Decoded);
```

## MD5
```js
const DLCrypto = require('dl-crypto-util').com.d10ng.crypto;
const content = "1qaz2wsx3edc4rfv";
// 输出32位小写的16进制加密数据
const encoded = DLCrypto.md5(content);
```