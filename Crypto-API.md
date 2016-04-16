OpenDHT provides a simple, easy to use C++ cryptographic API built on top on GnuTLS.

## `dht::crypto::PrivateKey`
`crypto::PrivateKey` represents an RSA private key.

Constructor allows to import an existing PEM or DER encoded private key:
```c++
PrivateKey(const Blob& key, const std::string& password = {});
```

A new RSA key pair can be generated using `PrivateKey::generate()`:
```c++
static PrivateKey PrivateKey::generate(unsigned key_length = 4096);
```

The corresponding public key can be obtained using `getPublicKey()`:
```c++
PublicKey PrivateKey::getPublicKey() const;
```

A private key can sign data:
```c++
Blob PrivateKey::sign(const Blob& data) const;
```

A private key can decrypt data previously encrypted with the corresponding public key:
```c++
Blob PrivateKey::decrypt(const Blob& encrypted_data) const;
```

Example use of `crypto::PrivateKey`:
```c++
auto key = dht::crypto::PrivateKey::generate();

// sign data
Blob data {5, 10};
Blob data_signature = key.sign(data);

// decrypt data
Blob encrypted = key.getPublicKey().encrypt(data);
Blob decrypted = key.decrypt(encrypted);
assert(encrypted == decrypted);
```

## `dht::crypto::PublicKey`
`crypto::PublicKey` represents an RSA public key.

Constructor allows to import an existing PEM or DER encoded public key:
```c++
PublicKey(const Blob& pk);
```

A public key can encrypt data:
```c++
Blob PublicKey::encrypt(const Blob& data) const;
```

A public key can check data signed by the corresponding private key:
```c++
bool PublicKey::checkSignature(const Blob& data, const Blob& signature) const;
```

Example use of `crypto::PublicKey`:
```c++
auto key = dht::crypto::PrivateKey::generate();
auto public_key = key.getPublicKey();

// check signature
Blob data {5, 10};
Blob signature = key.sign(data);
if (public_key.checkSignature(data, signature))
    std::cout << "signature matches !" std::endl;

// encrypt data
Blob encrypted = public_key.encrypt(data);
Blob decrypted = key.decrypt(encrypted);
assert(encrypted == decrypted);
```


## `dht::crypto::Certificate`
`crypto::Certificate` represents an x509 certificate.

Constructors allows to import an existing PEM or DER encoded certificate:
```c++
Certificate(const uint8_t* dat, size_t dat_size);
Certificate(const Blob& crt);
```
A new certificate can be generated using `generate()`:
```c++
static Certificate
Certificate::generate(const PrivateKey& key, const std::string& name, Identity ca = {});
```