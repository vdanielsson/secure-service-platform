# Lab 03: Diagnose a service that does not respond

"The service is down" can mean several things. I broke my local HTTP server in different ways to answer a troubleshooting question: **How can I tell which kind of failure I have?** I compared the client error, the listening socket, the process state, and the server log.

## Setup

I reused the practice directory from [Lab 01](local-http-troubleshooting.md), in Ubuntu on WSL with Python 3.14.4. This time the server ran in the background and wrote its log to a file, so the log survived after the server stopped.

```bash
cd ~/service-practice
nohup python3 -u -m http.server 8000 --bind 127.0.0.1 > ~/server.log 2>&1 &
```

## Reproduce the lab

Record the healthy state first:

```bash
curl -i http://127.0.0.1:8000/
ss -ltnp 'sport = :8000'
pgrep -af http.server
cat ~/server.log
```

Run one fault at a time, repeat the checks above, and restore the server before the next one.

**Stopped server.** Find the process ID (PID) with `pgrep`, then stop it. Restore it with the setup command.

```bash
kill <PID>
```

**Wrong port.** Stop the server, start it on port `8001`, then request port `8000`. Run `ss -ltnp` without a filter to find where it went.

```bash
nohup python3 -u -m http.server 8001 --bind 127.0.0.1 > ~/server.log 2>&1 &
```

**Frozen server.** Pause the process, request the page with a time limit, and check its state. `kill -CONT` resumes it.

```bash
kill -STOP <PID>
curl -i --max-time 5 http://127.0.0.1:8000/
ps -o pid,stat,args -p <PID>
kill -CONT <PID>
```

**Wrong directory.** Stop the server, start it from `/tmp`, then request the page and check where the process is running.

```bash
pkill -f http.server
cd /tmp
nohup python3 -u -m http.server 8000 --bind 127.0.0.1 > ~/server.log 2>&1 &
cd ~/service-practice
curl -i http://127.0.0.1:8000/
pgrep -af http.server
ls -l /proc/<PID>/cwd
```

## Observations

| State | `curl` on port `8000` | Listening socket | Process | Server log |
| --- | --- | --- | --- | --- |
| Healthy | `200 OK` | `127.0.0.1:8000` | Running | Startup line and `GET /` `200` |
| Stopped | Exit code `7`, could not connect | None on `8000` | Not found | Unchanged since the last request |
| Wrong port | Exit code `7`, could not connect | `127.0.0.1:8001` | Running with `8001` in its command | Startup line shows port `8001` |
| Frozen | Exit code `28`, timed out after 5 seconds | `LISTEN` on `8000`, `Recv-Q` `1` | State `T` (stopped) | Not checked |
| Wrong directory | An HTML directory listing of `/tmp` instead of the page | Not checked | Found by `pgrep`, with `/proc/<PID>/cwd` pointing to `/tmp` | Not checked |

## What I predicted and what happened

I expected the log to be the useful evidence after the server stopped. It survived, but it looked the same as before: nothing in it said the server was gone.

I expected a frozen server to disappear from `ss`. It was still listed as `LISTEN`, because the kernel holds the socket while the process is paused. `Recv-Q` showed one connection waiting for the server to accept it.

## What I learned

The client error narrows the search. Exit code `7` came back immediately, and in these tests it meant nothing was listening on that port. Exit code `28` meant `curl` gave up waiting, even though something was listening.

A listening socket does not prove that a service works, a failed connection does not prove that the process is gone, and a response does not prove that it is the right content.

The troubleshooting habit I took from this lab: **check the response, the socket, and the process before deciding what is wrong.** The steps are collected in the [local HTTP service runbook](../runbooks/local-http-service.md).
