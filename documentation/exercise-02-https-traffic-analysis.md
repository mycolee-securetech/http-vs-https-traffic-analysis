# Exercise 2: Capturing and Analysing HTTPS Traffic

## 1. Objective

The objective of this exercise was to capture HTTPS network traffic using Wireshark and examine how TLS protects data exchanged between a web browser and a website.

## 2. Lab Environment

- **Operating System:** Kali Linux
- **Browser:** Mozilla Firefox
- **Packet Analysis Tool:** Wireshark
- **Website:** https://altschoolafrica.com
- **Protocol:** HTTPS
- **Display Filter:** `tls`

## 3. Procedure

1. Opened AltSchool Africa's website using HTTPS in Firefox.
2. Started capturing network traffic in Wireshark.
3. Applied the `tls` display filter to identify TLS packets.
4. Refreshed the website to generate HTTPS traffic.
5. Identified TLS handshake packets, including Client Hello and Server Hello.
6. Selected a Server Hello packet and used **Follow → TCP Stream** to examine the TCP conversation.

## 4. Traffic Analysis and Observations

During the capture, the following TLS-related packets were observed:

| Packet | Observation |
|---|---|
| Client Hello | The browser initiated the TLS handshake and proposed connection parameters. |
| Server Hello | The server responded with its selected TLS connection parameters. |
| Application Data | Protected application traffic was exchanged over the encrypted connection. |

When the TCP stream was examined, the protected application data appeared encrypted and unreadable rather than displaying readable application content.

This demonstrated how HTTPS uses TLS to protect application data while it travels across a network.

## 5. Screenshots and Evidence

### Screenshot 1: HTTPS Website

![HTTPS Website](../screenshots/04-https-website.png)

### Screenshot 2: TLS Traffic in Wireshark

![TLS Filter and Server Hello](../screenshots/05-https-tls-filter.png)

### Screenshot 3: Encrypted TCP Stream

![Encrypted TCP Stream](../screenshots/06-https-follow-stream.png)

## 6. Key Findings

- HTTPS uses TLS to protect application data during transmission.
- The TLS handshake establishes the parameters used to secure the connection.
- Client Hello and Server Hello messages can be observed during the handshake.
- Protected application data appeared encrypted in the examined TCP stream.
- Network metadata, such as IP addresses, ports and some handshake information, may still be visible.

## 7. Conclusion

This exercise demonstrated how HTTPS and TLS protect web traffic from being easily read by someone monitoring the network. Unlike the HTTP traffic examined in Exercise 1, the protected application data observed in this exercise was encrypted.

This highlights the importance of HTTPS in securing communication between websites and users.
