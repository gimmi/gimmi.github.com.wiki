### Generate an RSA keypair with a 2048 bit private key

```
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -outform PEM -out private_key.pem
```

### Display information on private key

```
openssl rsa -text -in private_key.pem
```

### Display information on public key

```
openssl x509 -noout -text -nameopt multiline -in public_key.pem
```

[REF](https://superuser.com/a/1082178/165108)

### Extract public key from private key

```
openssl rsa -pubout -in private_key.pem -out public_key.pem
```

* [LINK](https://en.wikibooks.org/wiki/Cryptography/Generate_a_keypair_using_OpenSSL)
* [Descrizione dei vari formati file (PEM, DER, PKCS, ...)](https://www.sslshopper.com/ssl-converter.html)
* [Tools to bootstrap CAs, certificate requests, and signed certificates](https://github.com/square/certstrap)
