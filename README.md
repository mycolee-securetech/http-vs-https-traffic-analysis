# HTTP vs HTTPS Traffic Analysis Using Wireshark

## Project Overview

This project demonstrates the security differences between HTTP and HTTPS through practical network traffic analysis using Wireshark.

The objective is to understand how information travels between a web browser and a web server, investigate the visibility of transmitted data, and compare unencrypted HTTP communication with encrypted HTTPS communication.

During the practical investigation, HTTP traffic was captured from the crAPI demonstration website, while HTTPS traffic was examined using the AltSchool Africa website.

The captured packets were analysed using Wireshark display filters and stream-following features to understand how encryption protects information during transmission.

## Project Objectives

- Understand how HTTP and HTTPS communication works.
- Capture unencrypted HTTP traffic using Wireshark.
- Identify HTTP POST requests and inspect submitted data.
- Capture and analyse encrypted HTTPS traffic.
- Examine TLS handshake packets and encrypted application data.
- Compare the visibility and security of HTTP and HTTPS traffic.
- Understand why HTTPS is essential for protecting information transmitted over networks.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Practical testing environment |
| Wireshark | Network packet capture and analysis |
| Mozilla Firefox | Accessing the demonstration websites |
| HTTP | Unencrypted web communication |
| HTTPS/TLS | Encrypted web communication |

## Practical Exercises

### Exercise 1: Capturing Unencrypted HTTP Traffic

**Website:** http://crapi.apisec.ai/signup

The first exercise involved capturing HTTP traffic generated during a signup demonstration on the crAPI website.

Wireshark was used to capture network packets, apply the `http` display filter, identify HTTP POST requests, and inspect the communication using Follow → HTTP Stream.

The captured request revealed that submitted signup information, including the name, email address, phone number and password, was transmitted in readable form.

The server returned an HTTP 200 response confirming successful registration.

**Key Finding:** HTTP does not provide TLS encryption. Information transmitted through an unencrypted HTTP connection can be exposed to parties capable of intercepting the network traffic.

### Exercise 2: Capturing Encrypted HTTPS Traffic

**Website:** https://altschoolafrica.com

This exercise investigates HTTPS communication using Wireshark.

The captured traffic will be examined to identify TLS handshake packets, including Server Hello, and inspect the communication using Follow → TCP Stream.

The investigation will demonstrate how TLS encryption protects application data transmitted between a browser and a web server.

**Key Finding:** HTTPS uses TLS to protect application data in transit, making captured application content unreadable without the necessary decryption keys.

### Exercise 3: HTTP vs HTTPS Traffic Comparison

The final exercise compares the two traffic captures to identify their differences in data visibility, encryption and security.

The findings will explain why HTTPS is recommended for websites that handle sensitive information.

## Key Security Lessons

- HTTP transmits application data without TLS encryption.
- HTTP requests can expose submitted information when intercepted.
- HTTPS uses TLS to protect application data during transmission.
- Wireshark can help security analysts investigate network communication and identify potential security weaknesses.
- HTTPS is essential for protecting sensitive information exchanged between browsers and web servers.

## Project Evidence

Practical screenshots will be organised in the `screenshots/` directory.

Evidence includes:

- HTTP website and packet capture.
- HTTP POST request analysis.
- Readable HTTP stream.
- HTTPS website and TLS packet capture.
- TLS handshake analysis.
- Encrypted HTTPS stream.
- HTTP and HTTPS comparison.

## Conclusion

This project demonstrates the importance of encryption in web communication through practical packet analysis.

By comparing HTTP and HTTPS traffic, the investigation highlights how unencrypted communication can expose sensitive information and how HTTPS helps protect data during transmission.

Understanding these differences is an important foundation for network security, traffic analysis and Security Operations Centre (SOC) investigations.

---

**Author:** Mycolee SecureTech  
**Focus:** Cybersecurity | Network Security | Wireshark | Traffic Analysis

**Repository:** HTTP vs HTTPS Traffic Analysis Using Wireshark
