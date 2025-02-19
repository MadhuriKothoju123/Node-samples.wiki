* make a directory fomm root working directory director

* set default terminal to cmd in vs code 
``` java script
openssl version
mkdir nginx
openssl req -nodes -new -x509 -keyout nginx/server.key -out nginx/server.cert -days 365 -config "C:\Program Files\OpenSSL-Win64\bin\openssl.cfg"

```
* SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are cryptographic protocols that secure communication over the internet. TLS is the modern version of SSL, with stronger encryption.

* SSL 3.0 → Deprecated (Insecure)
* TLS 1.0 & 1.1 → Deprecated (Weak security)
* TLS 1.2 & 1.3 → Modern standards (Secure & Recommended)
* 🔹 How it works:

* TLS encrypts the data before sending it over the network.
* It uses asymmetric encryption (public & private keys) to establish a secure connection.
* The server has an SSL/TLS certificate issued by a Certificate Authority (CA).
* The client (browser) verifies the certificate to ensure it's a trusted connection.
