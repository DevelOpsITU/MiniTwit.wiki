# Vulnerability scanning done with OWASP tool: [ZAP](https://www.zaproxy.org/)

https://github.com/DevelOpsITU/MiniTwit/blob/dev/Docs/ZAP_Scanning_Report.pdf





# SSLyze
To check our SSL/TLS setup, we used SSLyze, which is a scanning tool that can connect to our server and check encryption settings and if we are vulnerable to known TLS attacks. Similiarly a scan for www.grafana.thomsen-it.dk, was done which resulted in the same.
```
└─$ sslyze www.thomsen-it.dk 
 
 CHECKING HOST(S) AVAILABILITY
 -----------------------------
 
   www.thomsen-it.dk:443                       => 138.68.125.107 
 
 
 
 
 SCAN RESULTS FOR WWW.THOMSEN-IT.DK:443 - 138.68.125.107
 -------------------------------------------------------
 
 * OpenSSL Heartbleed:
                                          OK - Not vulnerable to Heartbleed
 
 * TLS 1.2 Cipher Suites:
     Attempted to connect using 156 cipher suites; the server rejected all cipher suites.
 
 * SSL 2.0 Cipher Suites:
     Attempted to connect using 7 cipher suites; the server rejected all cipher suites.
 
 * Downgrade Attacks:
       TLS_FALLBACK_SCSV:                 OK - Supported
 
 * TLS 1.1 Cipher Suites:
     Attempted to connect using 80 cipher suites; the server rejected all cipher suites.
 
 * Deflate Compression:
                                          OK - Compression disabled
 
 * OpenSSL CCS Injection:
                                          OK - Not vulnerable to OpenSSL CCS injection
 
 * Certificates Information:
       Hostname sent for SNI:             www.thomsen-it.dk
       Number of certificates detected:   1
 
 
     Certificate #0 ( _RSAPublicKey )
       SHA1 Fingerprint:                  2cd12364a5c053a8454b63f6460594159ea9823a
       Common Name:                       thomsen-it.dk
       Issuer:                            R3
       Serial Number:                     369164813067298881951919938478230495824954
       Not Before:                        2022-02-26
       Not After:                         2022-05-27
       Public Key Algorithm:              _RSAPublicKey
       Signature Algorithm:               sha256
       Key Size:                          2048
       Exponent:                          65537
       DNS Subject Alternative Names:     ['thomsen-it.dk', 'www.thomsen-it.dk']
 
     Certificate #0 - Trust
       Hostname Validation:               OK - Certificate matches server hostname
       Android CA Store (9.0.0_r9):       OK - Certificate is trusted
       Apple CA Store (iOS 14, iPadOS 14, macOS 11, watchOS 7, and tvOS 14):OK - Certificate is trusted
       Java CA Store (jdk-13.0.2):        OK - Certificate is trusted
       Mozilla CA Store (2021-01-24):     OK - Certificate is trusted
       Windows CA Store (2021-02-08):     OK - Certificate is trusted
       Symantec 2018 Deprecation:         OK - Not a Symantec-issued certificate
       Received Chain:                    thomsen-it.dk --> R3 --> ISRG Root X1
       Verified Chain:                    thomsen-it.dk --> R3 --> ISRG Root X1
       Received Chain Contains Anchor:    OK - Anchor certificate not sent
       Received Chain Order:              OK - Order is valid
       Verified Chain contains SHA1:      OK - No SHA1-signed certificate in the verified certificate chain
 
     Certificate #0 - Extensions
       OCSP Must-Staple:                  NOT SUPPORTED - Extension not found
       Certificate Transparency:          WARNING - Only 2 SCTs included but Google recommends 3 or more
 
     Certificate #0 - OCSP Stapling
                                          NOT SUPPORTED - Server did not send back an OCSP response
 
 * Session Renegotiation:
       Client Renegotiation DoS Attack:   OK - Not vulnerable
       Secure Renegotiation:              OK - Supported
 
 * TLS 1.3 Cipher Suites:
     Attempted to connect using 5 cipher suites.
 
     The server accepted the following 3 cipher suites:
        TLS_CHACHA20_POLY1305_SHA256                      256       ECDH: X25519 (253 bits)
        TLS_AES_256_GCM_SHA384                            256       ECDH: X25519 (253 bits)
        TLS_AES_128_GCM_SHA256                            128       ECDH: X25519 (253 bits)
 
 
 * SSL 3.0 Cipher Suites:
     Attempted to connect using 80 cipher suites; the server rejected all cipher suites.
 
 * TLS 1.2 Session Resumption Support:
      With Session IDs: OK - Server only supports TLS 1.3 which doesn't support Session IDs.
      With TLS Tickets: OK - Server only supports TLS 1.3 which doesn't support TLS tickets.
 
 * TLS 1.0 Cipher Suites:
     Attempted to connect using 80 cipher suites; the server rejected all cipher suites.
 
 * ROBOT Attack:
                                          OK - Not vulnerable, RSA cipher suites not supported.
 
 * Elliptic Curve Key Exchange:
       Supported curves:                  X25519, X448, prime256v1, secp384r1, secp521r1
       Rejected curves:                   prime192v1, secp160k1, secp160r1, secp160r2, secp192k1, secp224k1, secp224r1, secp256k1, sect163k1, sect163r1, sect163r2, sect193r1, sect193r2, sect233k1, sect233r1, sect239k1, sect283k1, sect283r1, sect409k1, sect409r1, sect571k1, sect571r1
 
 
 SCAN COMPLETED IN 9.90 S


```

# Hostedscan.com
Using [https://hostedscan.com/](https://hostedscan.com/)'s free tier we got the following, which is a duplicate of what we found running the OWASP ZAP program.
![image](https://user-images.githubusercontent.com/11947367/162926105-af872dea-20e8-4bab-b450-81a933f67458.png)

We also got a simple portscan, which can be replicated with a tool like nmap

![image](https://user-images.githubusercontent.com/11947367/162926639-1fd7db1c-3020-4d94-904a-c5d361e21db9.png)



# Mozilla Observatory
Using [Mozilla's "Observatory tests"](https://observatory.mozilla.org/analyze/thomsen-it.dk) we can check for: 
"preventative measure against cross-site scripting attacks, man-in-the-middle attacks, cross-domain information leakage, cookie compromise, content delivery network compromise, and improperly issued certificates."[[Quote from FAQ]](https://observatory.mozilla.org/faq/) I could not get it to do a HTTP test.
They offer this [page](https://wiki.mozilla.org/Security/Server_Side_TLS#Modern_compatibility), which is a recommendation of TLS settings to use. They also link to [securityheaders.com](https://securityheaders.com/?followRedirects=on&hide=on&q=https://thomsen-it.dk)  which is a site created by Probely, which does professional securty scans. They complain about missing headers:
![image](https://user-images.githubusercontent.com/11947367/163826885-6d4534b4-7afe-4674-8de8-c7ac00f70b99.png)

