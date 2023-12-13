## RSA
### 1、创建密钥对
```java
import com.d10ng.crypto.*;

/**
 * 生成RSA密钥对
 * @param keyFormat KeyFormat 密钥格式，默认PKCS1
 * @param keyLength Int 密钥长度，默认2048位，可以根据需要调整，建议2048及以上
 * @return Array<String> 公钥和私钥
 */
String[] keyPair = RSA_jvmKt.generateRSAKeyPair(KeyFormat.PKCS8, 2048);
// 获取公钥
String publicKey = keyPair[0];
// 获取私钥
String privateKey = keyPair[1];
```
### 2、公钥加密
```java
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
// 公钥加密 RSA/ECB/PKCS1Padding
String encrypted = RSA_jvmKt.rsaPublicEncrypt("Hello World!", publicKey, RSAEncryptMode.ECB, RSAFillMode.PKCS1Padding, null, null);
// 公钥加密 RSA/ECB/OAEPWithSHA-256AndMGF1Padding
String encrypted2 = RSA_jvmKt.rsaPublicEncrypt("Hello World!", publicKey, RSAEncryptMode.ECB, RSAFillMode.OAEP, HashAlgorithm.SHA256, MGFHashAlgorithm.SHA1);
```
### 3、私钥解密
```java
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
// 私钥解密 RSA/ECB/PKCS1Padding
String decrypted = RSA_jvmKt.rsaPrivateDecrypt(encrypted, privateKey, RSAEncryptMode.ECB, RSAFillMode.PKCS1Padding, null, null);
// 私钥解密 RSA/ECB/OAEPWithSHA-256AndMGF1Padding
String decrypted2 = RSA_jvmKt.rsaPrivateDecrypt(encrypted2, privateKey, RSAEncryptMode.ECB, RSAFillMode.OAEP, HashAlgorithm.SHA256, MGFHashAlgorithm.SHA1);
```

## AES
### 1、加密
```java
/**
 * AES加密
 * @param content String 待加密内容
 * @param aesMode AESMode 工作模式
 * @param fillMode AESFillMode 填充模式
 * @param key String 密钥，只支持字母与数字，密钥长度支持128位、192位、256位，默认128位，输入的密钥长度不足时，会自动在前面补0
 * @param iv String? 向量，只支持字母与数字，最大长度为16位，如果为null或者空则使用密钥并截取前16位
 * @return String
 */
// 加密 AES/CBC/PKCS7Padding
String encrypted = AESKt.aesEncrypt(content, AESMode.CBC, AESFillMode.PKCS7Padding, key, iv); 
// 加密 AES/ECB/PKCS7Padding
String encrypted2 = AESKt.aesEncrypt(content, AESMode.ECB, AESFillMode.PKCS7Padding, key, iv);
```
### 2、解密
```java
/**
 * AES解密
 * @param content String 待解密内容
 * @param aesMode AESMode 工作模式
 * @param fillMode AESFillMode 填充模式
 * @param key String 密钥，只支持字母与数字，密钥长度支持128位、192位、256位，默认128位，输入的密钥长度不足时，会自动在前面补0
 * @param iv String? 向量，只支持字母与数字，最大长度为16位，如果为null或者空则使用密钥并截取前16位
 * @return String
 */
// 解密 AES/CBC/PKCS7Padding
String decrypted = AESKt.aesDecrypt(encrypted, AESMode.CBC, AESFillMode.PKCS7Padding, key, iv);
// 解密 AES/ECB/PKCS7Padding
String decrypted2 = AESKt.aesDecrypt(encrypted2, AESMode.ECB, AESFillMode.PKCS7Padding, key, iv);
```

## Base64

```java
String content = "Hello World!";
// Base64 编码
String encoded = Base64Kt.encodeBase64(content);
// Base64 解码
String decoded = Base64Kt.decodeBase64(encoded);
```

## MD5

```java
String content = "Hello World!";
// 输出32位小写的16进制加密数据
String encoded = MD5Kt.md5(content);
```