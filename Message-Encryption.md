![](https://i.imgur.com/d0amtqs.png)

If Diffie-Hellman is enabled in the NetworkingConfiguration, an EC Diffie-Hellman key exchange will take place during the MLAPI handshake. This key exchange is susceptible to a man in the middle attack. During a player hosted session, there is not too much you can do about this unless you have a separate way of securely communicating. 

However, if the servers are dedicated you can enable detection (not prevention) of a man in the middle attack. This requires you to provide a private RSA key for the server and the clients need to have the servers public key. These can be set during runtime, hardcoded, loaded from file, or from a secure tunnel. That's up to you. (Check the NetworkingConfiguration for more info)

The key exchange works like this:
* Client sends its MLAPI handshake and includes its public data for the key exchange
* Server receives the handshake and saves the encryption key

if SignKeyExchange is enabled
* Server sends its public data for the exchange and then sends a signed copy of it (signed with the server private key)
* Client receives the server public data and creates the same key as the Server has done.
* Client decrypts the encrypted version with the server Public Key. If the unsigned version doesn't match the decrypted signed version. The client will disconnect as someone has altered the exchange.

if SignKeyExchange is disabled
* Server sends its public data for the exchange
* Client receives the server public data for and saves the encryption key

### Usage
To encrypt or decrypt a stream. Use the CryptographyHelper.DecryptStream and CryptographyHelper.EncryptStream methods.