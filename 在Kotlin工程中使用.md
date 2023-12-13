## RSA
### 1、创建密钥对
```kotlin
/**
 * 生成RSA密钥对
 * @param keyFormat KeyFormat 密钥格式，默认PKCS1
 * @param keyLength Int 密钥长度，默认2048位，可以根据需要调整，建议2048及以上
 * @return Array<String> 公钥和私钥
 */
val pkcs8KeyPair2048 = generateRSAKeyPair(KeyFormat.PKCS8, 2048)
println("Public Key (PKCS8)  2048: \n${pkcs8KeyPair2048[0]}")
println("Private Key (PKCS8) 2048: \n${pkcs8KeyPair2048[1]}")
```
### 2、公钥加密
```kotlin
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
fun rsaPublicEncrypt(
    data: String,
    publicKey: String,
    encryptMode: RSAEncryptMode = RSAEncryptMode.ECB,
    fillMode: RSAFillMode = RSAFillMode.PKCS1Padding,
    hashAlgorithm: HashAlgorithm? = null,
    mgfHashAlgorithm: MGFHashAlgorithm? = null
): String
```
### 3、私钥解密
```kotlin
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
fun rsaPrivateDecrypt(
    data: String,
    privateKey: String,
    encryptMode: RSAEncryptMode = RSAEncryptMode.ECB,
    fillMode: RSAFillMode = RSAFillMode.PKCS1Padding,
    hashAlgorithm: HashAlgorithm? = null,
    mgfHashAlgorithm: MGFHashAlgorithm? = null
): String
```

## AES
### 1、加密
```kotlin
/**
 * AES加密
 * @param content String 待加密内容
 * @param aesMode AESMode 工作模式
 * @param fillMode AESFillMode 填充模式
 * @param key String 密钥，只支持字母与数字，密钥长度支持128位、192位、256位，默认128位，输入的密钥长度不足时，会自动在前面补0
 * @param iv String? 向量，只支持字母与数字，最大长度为16位，如果为null或者空则使用密钥并截取前16位
 * @return String
 */
fun aesEncrypt(
    content: String,
    aesMode: AESMode = AESMode.CBC,
    fillMode: AESFillMode = AESFillMode.PKCS7Padding,
    key: String,
    iv: String? = null
): String
```
### 2、解密
```kotlin
/**
 * AES解密
 * @param content String 待解密内容
 * @param aesMode AESMode 工作模式
 * @param fillMode AESFillMode 填充模式
 * @param key String 密钥，只支持字母与数字，密钥长度支持128位、192位、256位，默认128位，输入的密钥长度不足时，会自动在前面补0
 * @param iv String? 向量，只支持字母与数字，最大长度为16位，如果为null或者空则使用密钥并截取前16位
 * @return String
 */
fun aesDecrypt(
    content: String,
    aesMode: AESMode = AESMode.CBC,
    fillMode: AESFillMode = AESFillMode.PKCS7Padding,
    key: String,
    iv: String? = null
): String
```

## Base64
```kotlin
// Base64编码
fun String.encodeBase64(): String

// Base64解码
fun String.decodeBase64(): String
```

## MD5
```kotlin
// 输出32位小写的16进制加密数据
fun md5(data: String): String
```