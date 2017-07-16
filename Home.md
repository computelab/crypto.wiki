### Basics

* Random number generation
* Hashing
* Symmetric encryption
* Asymmetric encryption

### Java

[JCA (Java Cryptography Architecture)](http://docs.oracle.com/javase/8/docs/technotes/guides/security/crypto/CryptoSpec.html)

JSSE (Java Secure Socket Extensions)

[Standard algorithm names](http://docs.oracle.com/javase/8/docs/technotes/guides/security/StandardNames.html)

### Tools

openssl

keytool

### Bouncy Castle

[Bouncy Castle Specifications](https://bouncycastle.org/specifications.html)

[Bouncy Castle GitHub mirror](https://github.com/bcgit/bc-java)

[Bouncy Castle tests](https://github.com/bcgit/bc-java/tree/master/core/src/test/java/org/bouncycastle/crypto/test)

[Bouncy Castle API](https://www.bouncycastle.org/docs/docs1.5on/index.html)

[Bouncy Castle PKIX API](https://www.bouncycastle.org/docs/pkixdocs1.5on/index.html)

[Bouncy Castle OpenPGP API](https://www.bouncycastle.org/docs/pgdocs1.5on/index.html)

##### Algorithm Names

TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256

* TLS: Or SSL, protocol
* ECDHE: EC, elliptical curve, algorithm; DHE, E is ephemeral, for forward secrecy
* ECDSA_WITH_AES_128: Symmetrical encryption after key exchange
* GCM: Cipher mode
* SHA256: Hashing

### Keys

#### Interfaces

0. [Destroyable](https://docs.oracle.com/javase/8/docs/api/javax/security/auth/Destroyable.html)

1. [Key](https://docs.oracle.com/javase/8/docs/api/java/security/Key.html)

* getAlgorithm(): String -- the name of the algorithm that uses this key
* getEncoded(): byte[] -- for transmitting the key outside the JVM

2. [SecretKey](https://docs.oracle.com/javase/8/docs/api/javax/crypto/SecretKey.html)

"Group (and provide type safety for) all secret key interfaces."

3. [PBEKey](https://docs.oracle.com/javase/8/docs/api/javax/crypto/interfaces/PBEKey.html)

Password-based encryption key. Extends SecretKey and Destroyable.

* getIterationCount(): int
* getPassword(): char[] -- wipe out the char array after use
* getSalt(): byte[]

4. PrivateKey, PublicKey

Under which, there are DHPrivateKey, DHPublicKey, ECPrivateKey, ECPublicKey, RSAPrivateKey, RSAPublicKey, etc.

Extends SecretKey and Destroyable.

SecretKeySpec

### Certificates

Java certificate authority (or root certificate): jre/lib/security/cacerts

### Applications

* ID generation
* [S3 HMAC request signing](http://docs.aws.amazon.com/AmazonS3/latest/dev/RESTAuthentication.html); you can similarly sign the response using HMAC.
* Encryption at rest (one key per item)
* Data upload with a special example of code publishing
* SSL, TLS
* JWT, JWS, JWE
* OAuth
* Data upload using JWE