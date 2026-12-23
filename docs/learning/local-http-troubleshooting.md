# Lab 01: Run and troubleshoot a local HTTP service

I ran a local HTTP server in Ubuntu on WSL to answer a basic troubleshooting question: **How can I tell whether a request reached the server?** I compared three sources of evidence: the client response, Linux’s list of listening sockets, and the server log.

## Setup

I used Python’s built-in HTTP server to serve a static `index.html` file from a dedicated practice directory. The server listened on `127.0.0.1:8000`, the local loopback address on port `8000`. I kept the server running in one terminal and sent requests from a second.

## Reproduce the lab

In the first Ubuntu terminal, create the practice file and start the server:

```bash
mkdir -p ~/service-practice
cd ~/service-practice
printf 'Hello from my first local service\n' > index.html
python3 -m http.server 8000 --bind 127.0.0.1
```

In a second Ubuntu terminal, request the home page, check the listening socket, and request a missing file:

```bash
curl -i http://127.0.0.1:8000/
ss -ltnp 'sport = :8000'
curl -i http://127.0.0.1:8000/does-not-exist
```

Check the request logs in the first terminal. Then press **Ctrl+C** in that terminal to stop the server. Back in the second terminal, repeat the request and check whether anything is still listening on port `8000`:

```bash
curl -i http://127.0.0.1:8000/does-not-exist
ss -ltnp 'sport = :8000'
```

## Observations

| Test | Client result | Supporting evidence |
| --- | --- | --- |
| Requested `/` while the server was running | `200 OK`. The response body contained `Hello from my first local service`. | `ss` showed a listener on `127.0.0.1:8000`, and the server logged `GET /` with status `200`. |
| Requested `/does-not-exist` while the server was running | `404 Not Found`. | The server logged `GET /does-not-exist` with status `404`. |
| Stopped the server and repeated the request | `curl` reported a connection failure. No HTTP status code was returned. | `ss` no longer showed a listener on port `8000`. |

## What I learned

The same URL produced two different failures. With the server running, `404 Not Found` meant the request reached the server and the server replied that it couldn’t find the resource. After I stopped the server, the connection failed before any HTTP response arrived. The socket check corroborated what `curl` reported: nothing was listening on port `8000`.

The troubleshooting habit I took from this lab: **check whether the client can connect, then use the HTTP response and server logs to narrow down the cause.**
