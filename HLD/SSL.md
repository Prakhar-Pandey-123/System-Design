Let’s understand the complete process using Amazon as an example
### **1. HTTP and the problem with plain text**

Suppose you open Amazon and log in using your email and password.

Your browser (client) sends your login information to Amazon's server. The server verifies the information and sends back a response.

This is called client-server request-response communication.

The problem with HTTP is that it sends data without encryption. If an attacker intercepts your request while it is travelling, they can read your password.

This is called a Man-in-the-Middle (MITM) attack.

### **2. Encryption and decryption**

To solve this problem, we use encryption.

- Encryption: Converting readable data into unreadable data.
- Decryption: Converting unreadable data back into readable data.

For example, your password `hello123` might become something like `X7@p9#k`.

Even if an attacker intercepts this encrypted data, they cannot easily understand it without the correct key.

### **3. Symmetric encryption**

In symmetric encryption, the client and server use the same secret key for encryption and decryption.

Suppose Amazon and your browser both have a secret key called K.

1. Your browser encrypts your password using K.
2. Amazon receives the encrypted password.
3. Amazon decrypts it using the same key K.
4. Amazon can now read your password.

Symmetric encryption is very fast, so it is suitable for transferring large amounts of data.

But there is a major problem.

How will your browser and Amazon securely share this secret key in the first place?

If your browser sends the key over an insecure connection, an attacker could intercept it. Now the attacker can decrypt the entire communication.

### **4. Asymmetric encryption**

To solve the key-sharing problem, we use asymmetric cryptography.

Instead of one key, it uses two mathematically related keys:

- Public key: Can be shared with anyone.
- Private key: Must remain secret with its owner.

For example, Amazon generates both keys.

1. Amazon shares its public key with your browser.
2. Your browser uses Amazon's public key to encrypt a message.
3. Amazon receives the encrypted message.
4. Amazon decrypts it using its private key.

Even if an attacker intercepts the encrypted message, they cannot decrypt it using the public key.

The problem is that asymmetric cryptography is generally slower than symmetric encryption.

### **5. Hybrid encryption**

Now we have two methods:

- Symmetric encryption is fast but has a key-sharing problem.
- Asymmetric cryptography helps establish secure communication but is relatively expensive.

So, why not combine both?

This is called hybrid encryption.

Let's understand the complete process.

Step 1: Amazon generates its public and private keys.

Amazon keeps its private key secret and shares its public key with your browser.

Step 2: Your browser generates a random secret key.

Suppose your browser generates a symmetric key called K.

This is the key that will eventually be used for fast, encrypted communication.

Step 3: Your browser encrypts K.

Instead of directly sending K over the internet, your browser encrypts K using Amazon's public key.

Step 4: Your browser sends the encrypted K to Amazon.

An attacker may intercept the encrypted key, but they cannot decrypt it because they do not have Amazon's private key.

Step 5: Amazon decrypts K.

Amazon uses its private key to decrypt the received information and obtains K.

Now both your browser and Amazon have the same secret key K.

Step 6: Both start using symmetric encryption.

From now on, your browser and Amazon can use symmetric encryption for transferring actual data, such as passwords, product searches and payment information.

This is much faster than using asymmetric encryption for every message.

This is a simplified explanation of hybrid encryption. Modern HTTPS generally uses a key-agreement process to establish shared secrets rather than directly sending an encrypted symmetric key.

### **6. Reverse proxy attack — the remaining problem**

There is still a problem with the above approach.

How does your browser know that the public key it received actually belongs to Amazon?

Suppose an attacker is sitting between your browser and Amazon.

1. Your browser requests Amazon's public key.
2. The attacker intercepts the request.
3. Instead of providing Amazon's public key, the attacker provides their own public key.
4. Your browser assumes that this public key belongs to Amazon.
5. Your browser encrypts its secret key using the attacker's public key.
6. The attacker decrypts it using their own private key.

Now the attacker knows the secret key used by your browser.

The attacker can also establish a separate encrypted connection with the real Amazon server and forward requests and responses between both parties.

Your browser thinks it is communicating with Amazon, but it is actually communicating with the attacker.

This is why encryption alone is not enough. We also need to verify the identity of the server.

### **7. SSL certificates**

To solve this identity problem, we use SSL certificates, commonly called TLS certificates today.

A certificate is a digital document that connects a website's domain name with its public key.

For example, Amazon's certificate contains information such as:

- Domain name: amazon.com
- Amazon's public key
- Certificate validity period
- Certificate Authority information
- Digital signature of the Certificate Authority

But what if the attacker creates a fake certificate?

This is where Certificate Authorities come into the picture.

### **8. Certificate Authority (CA)**

A Certificate Authority is a trusted organization responsible for issuing and digitally signing certificates.

For example, Let's Encrypt is a Certificate Authority.

Your browser or operating system already trusts certain Certificate Authorities.

Instead of blindly trusting Amazon, your browser trusts a certificate issued through a trusted CA.

### **9. How an SSL certificate is created**

Step 1: Amazon generates a public and private key pair.

Amazon keeps its private key secret.

Step 2: Amazon requests a certificate from a CA.

It provides its domain name, public key and other required information.

Step 3: The CA verifies domain ownership.

The CA checks whether Amazon actually controls the domain `amazon.com`.

Step 4: The CA digitally signs the certificate.

The CA uses its own private key to create a digital signature for the certificate.

This signature allows browsers to verify that the certificate was issued by the CA and has not been modified.

Step 5: Amazon receives and installs the certificate.

Amazon can now provide this certificate to browsers whenever they connect to its server.

### **10. How HTTPS communication actually works**

Suppose you open `https://amazon.com`.

The following process takes place:

1. Your browser connects to Amazon's server.
1. Amazon sends its certificate to the browser.
2. Browser extracts Amazon's public key and hostname from the certificate.
3. Browser uses the CA's public key to verify the CA's digital signature.
4. If the signature is valid, the browser knows the certificate's contents haven't been modified and were signed by the trusted CA.
5. Browser checks whether the certificate's hostname matches amazon.com
7. Both establish shared encryption keys securely.
8. Actual data transfer begins using symmetric encryption.

### **11. How the browser detects an attacker's fake public key**

Suppose an attacker replaces Amazon's public key with their own public key inside the certificate.

The browser will detect the problem because changing the public key also invalidates the CA's digital signature.

Alternatively, if the attacker creates an entirely new fake certificate, it will not have a valid trusted signature for Amazon's domain under normal circumstances.

The browser will reject the certificate and display a security warning.

### **12. Final understanding**

- HTTP → Transfers data without built-in encryption.
- Symmetric encryption → Fast encryption using shared secret keys.
- Asymmetric cryptography → Helps establish secure communication and verify identity.
- Hybrid encryption → Combines symmetric and asymmetric cryptography.
- SSL certificate → Connects a domain name with a public key.
- CA → Verifies domain control and digitally signs certificates.
- HTTPS → Uses TLS to authenticate the server and protect data during transmission.

The main thing to remember is that HTTPS solves two major problems: keeping your data secret and making sure you are communicating with the actual server.