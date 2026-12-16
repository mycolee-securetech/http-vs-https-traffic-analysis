# Exercise 3: HTTP vs HTTPS Comparison and Security Findings

## 1. Objective

The objective of this exercise was to compare HTTP and HTTPS traffic captured in Wireshark and understand how encryption affects the confidentiality of data transmitted across a network.

## 2. Comparison of HTTP and HTTPS

During Exercise 1, HTTP traffic was captured from a demonstration website. During Exercise 2, HTTPS traffic was captured from AltSchool Africa.

The following differences were observed:

| Feature | HTTP | HTTPS |
|---|---|---|
| Encryption | No TLS encryption | Uses TLS encryption |
| Data visibility | Application data may be readable | Protected application data is encrypted |
| Wireshark analysis | Readable HTTP requests and responses were observed | TLS handshake and encrypted application records were observed |
| Security | Does not provide transport encryption | Provides confidentiality and helps protect data integrity |
| Default port | 80 | 443 |

## 3. Practical Findings

### HTTP Findings

- Wireshark displayed the HTTP POST request.
- The HTTP stream exposed readable application data.
- The captured request demonstrated the risk of transmitting sensitive information without transport encryption.

### HTTPS Findings

- Wireshark displayed TLS handshake messages, including Client Hello and Server Hello.
- TLS Application Data packets were observed.
- The examined TCP stream showed encrypted, unreadable application data.
- Some network metadata, such as IP addresses, ports and handshake information, remained visible.

## 4. Security Implications

The practical comparison demonstrated why HTTPS is important for secure web communication.

HTTP traffic can expose application information to someone who has access to the network traffic. HTTPS uses TLS to protect application data, making it significantly harder for an unauthorised observer to read or modify information in transit.

However, HTTPS does not hide every detail of a network connection. Some metadata can remain visible, and HTTPS does not automatically make a website or its application secure against every type of attack.

## 5. Screenshots and Evidence

### HTTP Evidence

![HTTP Traffic Analysis](../screenshots/03-http-follow-stream.png)

### HTTPS Evidence

![HTTPS Encrypted Traffic](../screenshots/06-https-follow-stream.png)

### TLS Handshake Evidence

![TLS Handshake](../screenshots/05-https-tls-filter.png)

## 6. Key Lessons Learned

- HTTP transmits application data without TLS encryption.
- HTTPS uses TLS to protect application data in transit.
- Wireshark can help security analysts identify protocols and investigate network traffic.
- TLS handshake messages can be observed even when application data is encrypted.
- Encryption is an important part of protecting sensitive information during network communication.

## 7. Conclusion

This project provided practical experience capturing and analysing HTTP and HTTPS traffic using Wireshark.

The comparison showed that HTTP traffic can expose readable application information, while HTTPS protects application data through TLS encryption.

Understanding these differences is useful in cybersecurity, particularly for network monitoring, traffic analysis and identifying insecure communication.
