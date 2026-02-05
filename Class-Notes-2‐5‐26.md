### Digital Certificates 

- Provide:
- Confidentiality: Contain the Public Key used for encryption 
- Authentication: Signed by Trusted Certificate Authority CA

- Remember Certificates contain the public key plus other public information about a server or user 
- Certificates must have a corresponding Private Key that only the server or user should use

---

### How CA's work with TLS

- CA has a Private/Public Key Pair 
- Client(Alice) has a copy of the CA Public Key in trusted CA list 
- Server(Bob) has its certificate signed by CA Private Key
- Client knows that Server Certificate is valid by checking the signature with CA pub key  