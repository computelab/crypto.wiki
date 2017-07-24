### Java

[JCA (Java Cryptography Architecture)](http://docs.oracle.com/javase/8/docs/technotes/guides/security/crypto/CryptoSpec.html)

JSSE (Java Secure Socket Extensions)

[Standard algorithm names](http://docs.oracle.com/javase/8/docs/technotes/guides/security/StandardNames.html)

[The Java Tutorials -- Security Features in Java SE](http://docs.oracle.com/javase/tutorial/security/TOC.html)

### Keys

#### Interfaces

    Key
     |
     |__ SecretKey: Group all secret key interfaces and provide type safety
     |      |
     |      |__ PBEKey: Password-based encryption key
     |
     |__ PrivateKey
     |       |
     |       |__ RSAPrivateKey
     |       |
     |       |__ ECPrivateKey
     |       |
     |       |__ DHPrivateKey
     |
     |__ PublicKey
             |
             |__ RSAPublicKey
             |
             |__ ECPublicKey
             |
             |__ DHPublicKey
     
     Destroyable

##### [Key](https://docs.oracle.com/javase/8/docs/api/java/security/Key.html)

* getAlgorithm(): String -- the name of the algorithm that uses this key
* getEncoded(): byte[] -- for transmitting the key outside the JVM
* getFormat(): String -- the encoding format, e.g. "X.509" for RSA public key

##### [Destroyable](https://docs.oracle.com/javase/8/docs/api/javax/security/auth/Destroyable.html)

All the secret keys and private keys implement this interface. Call destroy() after the use of the key.

* destroy(): void
* isDestroyed(): boolean

##### [PBEKey](https://docs.oracle.com/javase/8/docs/api/javax/crypto/interfaces/PBEKey.html)

* getIterationCount(): int
* getPassword(): char[] -- wipe out the char array after use
* getSalt(): byte[]

#### Generating keys

(To be written)

#### Writing and reading keys

To save the key, use `Key.getEncoded(): byte[]`. If needed, base64 encode the bytes.

To load the key, use the [KeySpec](https://docs.oracle.com/javase/8/docs/api/java/security/spec/KeySpec.html) types. Depending on the type of the key,

* `SecretKeySpec(key: byte[], algorithm: String)` where `algorithm` can be looked up in [Standard Names](https://docs.oracle.com/javase/8/docs/technotes/guides/security/StandardNames.html). `SecretKeySpec` implements `Key` thus can be used directly as a key.
*

#### Key specs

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


### Basics

* Random number generation
* Hashing
* Symmetric encryption
* Asymmetric encryption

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