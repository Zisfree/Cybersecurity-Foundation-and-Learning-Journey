# HyperText Transfer Protocol Secure (HTTPS)
- HTTP used to transfer data in clear texts. This made it more vulnerable to MiTM(Man in The Middle) attacks.
- HTTPS solves this issue. HTTPS encrypts all data before sending it.
- Even if the user data is encrypted, the website's text URL is still readable. So, it's promoted to use encrypted DNS servers like 1.1.1.1

### How data flows in HTTPS
1. As usual our browser sends a request to the port 80 of the website.
2. The server redirects the client to secure HTTPS port 443 instead using 301(Move Permanently) code.
3. Then the client sends information about itself which is processed.
4. After that happens the key exchange(a cryptographic key exchange) to exchange the SSL certificates(Secure Sockets Layer) which encrypts the data sent. Nowadays TLS certificate is used.
5. After the certificate exchanged and verify the browser and server do a handshake(connecting).

## cURL for HTTPS
- In HTTPS the server and the user have to have a valid SSL/TSL certificate exchange otherwise it won't print the data.
- Modern browsers warn the user against an invalid SSL/TSL certificate.
- To skip certificate check we can use *-k* tag with curl.
