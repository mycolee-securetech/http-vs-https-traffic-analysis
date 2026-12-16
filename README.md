# HTTP vs HTTPS Traffic Analysis Using Wireshark

**Author:** Mycolee SecureTech  
**Focus:** Network Security | Traffic Analysis | Cybersecurity

## Project Overview

This project demonstrates the practical differences between HTTP and HTTPS through network traffic capture and analysis using Wireshark.

The goal was to understand how HTTP can expose readable application data, while HTTPS uses TLS encryption to protect application data during transmission.

## Objectives

- Capture and analyse HTTP traffic using Wireshark.
- Capture and identify HTTPS and TLS traffic.
- Examine HTTP requests and encrypted HTTPS traffic.
- Compare the security differences between HTTP and HTTPS.
- Understand the importance of encryption in network communication.

## Tools and Technologies

- Kali Linux
- Wireshark
- Mozilla Firefox
- HTTP
- HTTPS
- Transport Layer Security (TLS)

## Practical Exercises

### Exercise 1: Capturing Unencrypted HTTP Traffic

Captured HTTP traffic and examined HTTP requests using Wireshark. The Follow HTTP Stream feature demonstrated that application data could be viewed in readable form.

**Documentation:** [Exercise 1 — HTTP Traffic Analysis](documentation/exercise-01-http-traffic-analysis.md)

### Exercise 2: Capturing Encrypted HTTPS Traffic

Captured HTTPS traffic and examined TLS handshake messages, including Client Hello, Server Hello and Application Data. The TCP stream showed encrypted application data.

**Documentation:** [Exercise 2 — HTTPS Traffic Analysis](documentation/exercise-02-https-traffic-analysis.md)

### Exercise 3: HTTP vs HTTPS Comparison

Compared the captured HTTP and HTTPS traffic, identified their security differences and documented the importance of TLS encryption.

**Documentation:** [Exercise 3 — HTTP vs HTTPS Comparison](documentation/exercise-03-http-vs-https-comparison.md)

## Key Security Findings

| HTTP | HTTPS |
|---|---|
| Does not use TLS encryption | Uses TLS encryption |
| Application data may be readable | Application data is protected |
| Default port: 80 | Default port: 443 |
| Does not provide transport encryption | Provides confidentiality and integrity protection |

HTTPS does not hide all network metadata. IP addresses, ports and some TLS handshake information may still be visible during traffic analysis.

## Screenshots and Evidence

Practical screenshots from all three exercises are available in the [screenshots folder](screenshots/).

## Skills Demonstrated

- Network traffic capture and analysis
- Wireshark display filters
- HTTP request inspection
- TLS handshake identification
- Encrypted traffic analysis
- Network security fundamentals
- Technical documentation and reporting

## Conclusion

This project provided practical experience analysing HTTP and HTTPS traffic using Wireshark. It demonstrated how unencrypted HTTP traffic can expose readable application data, while HTTPS uses TLS to protect application data during transmission.

These skills are relevant to cybersecurity, particularly network monitoring, traffic analysis and identifying insecure communication.

---

**Mycolee SecureTech**  
*Cybersecurity Student | SOC Analyst in Training*
