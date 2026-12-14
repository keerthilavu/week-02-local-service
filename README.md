# Week 02 – Start and Inspect a Local Service

## 1. Project Overview

This project demonstrates how to start, inspect, test, and stop a local HTTP service using Python's built-in HTTP server.

The practical experiment uses a local web server running on the loopback IP address `127.0.0.1` and port `8000`.

The main objective is to understand how a local service behaves when it is running and when it is stopped.

## 2. Objectives

- Start a local HTTP server using Python.
- Inspect the HTTP response using the `curl` command.
- Identify the listening TCP socket.
- Compare the running and stopped states of the service.
- Understand successful and failed connection attempts.

## 3. Technologies and Tools Used

- Python 3
- HTML
- Visual Studio Code
- macOS Terminal
- curl
- lsof
- Git and GitHub

## 4. Project Structure

```text
week-02-local-service/
│
├── index.html
├── README.md
│
└── screenshots/
    ├── 01-server-running.png
    ├── 02-successful-response.png
    ├── 03-listening-socket.png
    └── 04-server-stopped.png
```

## 5. Implementation

### Lab 1 – Start and Inspect a Local Service

**Step 1: Create the HTML file**

Created an `index.html` file containing a simple webpage to be served through the local HTTP server.

**Step 2: Start the Python HTTP server**

Command:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Expected output:

```text
Serving HTTP on 127.0.0.1
port 8000
```

**Step 3: Inspect the HTTP response**

Command:

```bash
curl -I http://127.0.0.1:8000/
```

Expected result:

```text
HTTP/1.0 200 OK
```

The HTTP 200 status indicates that the server successfully responded to the request.

**Step 4: Inspect the listening socket**

Command used on macOS:

```bash
lsof -nP -iTCP:8000 -sTCP:LISTEN
```

This command identifies the process listening on TCP port 8000.

The Python process should appear in the output while the server is running.

Linux alternative:

```bash
ss -ltn
```

### Lab 2 – Compare Running and Stopped States

**Step 1: Stop the server**

Pressed `Ctrl + C` in the terminal where the Python server was running.

**Step 2: Repeat the HTTP request**

Command:

```bash
curl -I http://127.0.0.1:8000/
```

Expected result:

```text
curl: (7) Failed to connect to 127.0.0.1
```

**Step 3: Check the listening socket again**

Command:

```bash
lsof -nP -iTCP:8000 -sTCP:LISTEN
```

Expected result:

No matching listening process should remain on port 8000, provided another application has not taken the port.

## 6. Expected Results and Observations

| Test Condition | Expected Observation | Interpretation |
|---|---|---|
| Server running | HTTP 200 OK | Server is responding |
| Socket inspection | Python process listening | TCP service is active |
| Server stopped | Connection failure | Service is no longer accepting requests |
| Socket inspection after stopping | No matching listener | Server has stopped listening |

**Actual observations:** The expected results above should be compared with the actual terminal outputs captured during execution. See the screenshots folder for experimental evidence.

## 7. Key Findings

1. Python's built-in HTTP server can host a webpage locally.
2. The curl command can be used to verify the HTTP response.
3. Listening sockets help identify active network services.
4. Stopping the server causes subsequent connection attempts to fail when no other service is listening on the same port.

## 8. Evidence Classification

- **Confirmed local observations:** HTTP responses and TCP listening socket information obtained from the local machine.
- **Model results:** No AI or machine learning model was used.
- **Simulated records:** No simulated network traffic or external dataset was used.
- **Unknown items:** Remote accessibility and behaviour on other devices were not tested.

## 9. Limitations

- The server is bound to `127.0.0.1`, so it is accessible only from the local machine.
- The experiment uses Python's built-in HTTP server.
- No remote network communication was tested.
- The experiment focuses on basic HTTP service inspection and does not include advanced network security testing.

## 10. Conclusion

This practical demonstrates the basic lifecycle of a local HTTP service using Python.

The service was examined in both running and stopped states. HTTP responses were checked using curl, and the listening TCP socket was inspected using system networking tools.

The experiment helps understand how local web services operate and how command-line utilities can be used to monitor their availability.

## 11. How to Run the Project

**Prerequisites:**
- Python 3 installed.
- Terminal or command-line access.

**Instructions:**

1. Clone the repository:

```bash
git clone https://github.com/keerthilavu/week-02-local-service.git
```

2. Navigate to the project directory:

```bash
cd week-02-local-service
```

3. Start the local server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

4. Open the browser:

```text
http://127.0.0.1:8000/
```

5. Test the HTTP response in another terminal:

```bash
curl -I http://127.0.0.1:8000/
```

6. Stop the server using `Ctrl + C`.

7. Repeat the curl command to observe the failed connection.

---

**Repository:** https://github.com/keerthilavu/week-02-local-service

**Assignment:** Week 02 – Practical Assignment

**Topic:** Start and Inspect a Local Service
