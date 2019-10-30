Welcome to the AS471 wiki!

## 2. Configure the SSH server to your instance
### a. What is the private key?
Cryptographic algorithms which requires two separate keys, one of which is secret (or private) and one of which is public.Together they are known as a key-pair. In SSH, the public key cryptography is used in both directions(client-server), so two key pairs are used. One key pair is known as a host (server) key other one known as a user (client) key.
A user private key is key that is kept secret by the SSH user on client machine.User must never reveal the private key to anyone, including the server (server administrator), not to compromise user(client) identity.
To protect the private key, it should be generated locally on a user’s machine (e.g. using PuTTYgen) and stored encrypted by a passphrase. The passphrase should be long enough (that’s why it’s called passphrase, not password).
In AWS, for windows AMIs,the private key file is required to obtain the password used to log into your instance.For Linux AMI,the private key file allows you to securely SSH into your instance.You can download private key pair (*.pem file).

### b.What is the public key? 
A user public key is a counterpart to user private key. They are generated at the same time. The user public key can be safely revealed to anyone, without compromising user identity.

