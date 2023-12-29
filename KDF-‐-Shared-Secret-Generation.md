# Key Derivation Function - Shared Secret Generation

This module aims to generate a shared secret between the Proof System and the SuperGenius System. 

The Proover will have it's own private keys for Ethereum/Bitcoin, which will be used to sign public keys from SuperGenius. The signed message will then be encoded with the public key, meaning SuperGenius could decode and verify the validity of the signed message.

This singed message is a private parameter for zksnarks, so it doesn't need encrypting for that purpose.

This way for each Bitcoin/Ethereum address and SuperGenius key, there will be a unique value associated to it. An account key.

For now the proposed interfaces will constitute of a method that received a private key and a public key string and returns a encrypted signed message of this key:
```
string GenerateSharedSecret(const private_key &key, const string &sgnus_pub_key_value);
````
Also another interface is one that will check if a encrypted secret is valid:
```
bool CheckSharedSecret(const string &secret, const string &proover_key, const string &sgnus_key);
```


