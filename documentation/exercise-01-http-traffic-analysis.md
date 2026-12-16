# Exercise 1: Capturing Unencrypted HTTP Traffic Using Wireshark

## 1. Objective

The objective of this exercise was to capture and analyse unencrypted HTTP traffic using Wireshark and investigate whether information submitted through a web form could be viewed in readable form during network transmission.

## 2. Lab Environment

| Component | Description |
|---|---|
| Operating System | Kali Linux |
| Network Analysis Tool | Wireshark |
| Web Browser | Mozilla Firefox |
| Demonstration Website | http://crapi.apisec.ai/signup |
| Protocol Analysed | HTTP |
| HTTP Display Filter | `http` |

## 3. Practical Procedure

### Step 1: Accessing the HTTP Website

The crAPI demonstration website was opened in Firefox using its HTTP signup page.

The browser was used to access:

`http://crapi.apisec.ai/signup`

This provided the environment for observing unencrypted web communication.

**Evidence:**

![HTTP Signup Website](../screenshots/01-http-website.png)

### Step 2: Capturing HTTP Traffic

Wireshark was used to capture network traffic generated during the signup activity.

The following display filter was applied:

`http`

After submitting the signup form with dummy test information, Wireshark displayed HTTP packets, including POST requests.

The POST request was selected for further investigation.

**Evidence:**

![Wireshark HTTP Filter](../screenshots/02-http-wireshark-filter.png)

### Step 3: Inspecting the HTTP Stream

The captured POST request was inspected using:

**Right-click packet → Follow → HTTP Stream**

The HTTP Stream window displayed the request sent from the browser to the server.

The captured request contained:

- HTTP POST method.
- Destination host.
- Request headers.
- JSON request body.
- Submitted signup information.

The JSON request body contained the submitted name, email address, phone number and password in readable text.

This demonstrated that the application data was transmitted without TLS encryption.

**Evidence:**

![HTTP Follow Stream](../screenshots/03-http-follow-stream.png)

## 4. HTTP Request Analysis

The captured request included:

`POST /identity/api/auth/signup HTTP/1.1`

The request used the POST method to submit registration information to the server.

The request body was formatted as JSON:

```json
{
  "name": "[REDACTED]",
  "email": "[REDACTED]",
  "number": "[REDACTED]",

