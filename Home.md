Welcome to the AS471 wiki!

## 2. Configure the SSH server to your instance
### a. What is the private key?
Cryptographic algorithms which requires two separate keys, one of which is secret (or private) and one of which is public.Together they are known as a key-pair. In SSH, the public key cryptography is used in both directions(client-server), so two key pairs are used. One key pair is known as a host (server) key other one known as a user (client) key.
A user private key is key that is kept secret by the SSH user on client machine.User must never reveal the private key to anyone, including the server (server administrator), not to compromise user(client) identity.
To protect the private key, it should be generated locally on a user’s machine (e.g. using PuTTYgen) and stored encrypted by a passphrase. The passphrase should be long enough (that’s why it’s called passphrase, not password).
In AWS, for windows AMIs,the private key file is required to obtain the password used to log into your instance.For Linux AMI,the private key file allows you to securely SSH into your instance.You can download private key pair (*.pem file).

### b.What is the public key? 
A user public key is a counterpart to user private key. They are generated at the same time. The user public key can be safely revealed to anyone, without compromising user identity.

### c. Why do we need to configure SSH ?
SSH, or secure shell, is the most common way of connecting to Linux hosts for remote administration. Although the basics of connecting to a single host are often rather straight forward, this can become unwieldy and a much more complicated task when you begin working with a large number of remote systems.
OpenSSH allows you to provide customized client-side connection options. These can be saved to a configuration file that can be used to define per-host values.
Each user on your local system can maintain a client-side SSH configuration file. These can contain any options that you would use on the command line to specify connection parameters, allowing you to store your common connection items and process them automatically on connection.
The client-side configuration file is called `config` and it is located in your user’s home directory within the `.ssh` configuration directory.

