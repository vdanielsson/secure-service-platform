# Lab 02: Diagnose a file permission error

I removed my own read permission from a file that a local HTTP server was serving, to answer a troubleshooting question: **If the server says a file is not found, is it really missing?** I compared the client response, the server log, the file’s permissions, and the user the server ran as.

## Setup

I reused the practice directory and Python server from [Lab 01](local-http-troubleshooting.md), in Ubuntu on WSL with Python 3.14.4. The server listened on `127.0.0.1:8000` and ran as my normal user, without `sudo`. My username is written as `learner` below.

## Reproduce the lab

In the first Ubuntu terminal, start the server:

```bash
cd ~/service-practice
python3 -m http.server 8000 --bind 127.0.0.1
```

In a second terminal, record the healthy state:

```bash
curl -i http://127.0.0.1:8000/
ps -C python3 -o user,pid,args
ls -l ~/service-practice/index.html
```

Remove read permission from the file’s owner and repeat the request:

```bash
chmod u-r ~/service-practice/index.html
ls -l ~/service-practice/index.html
curl -i http://127.0.0.1:8000/
```

Diagnose the failure:

```bash
id
ps -C python3 -o user,pid,args
stat -c '%A %U %G %n' ~/service-practice/index.html
cat ~/service-practice/index.html
```

Restore the permission and request the page again:

```bash
chmod u+r ~/service-practice/index.html
ls -l ~/service-practice/index.html
cat ~/service-practice/index.html
curl -i http://127.0.0.1:8000/
```

## Observations

| State | File permissions | Client or command result | Server log |
| --- | --- | --- | --- |
| Healthy | `-rw-r--r--` | `200 OK` with `Hello from my first local service` | `GET /` `200` |
| Owner read removed | `--w-r--r--` | `404 File not found`. `cat` reported `Permission denied`. | `code 404, message File not found`, then `GET /` `404` |
| Owner read restored | `-rw-r--r--` | `cat` printed the file again. `200 OK` with `Hello from my first local service` | `GET /` `200` |

The evidence that identified the cause:

- `ps` showed the server running as `learner`.
- `stat` showed that `learner` owned the file and that the owner had write permission but no read permission.
- `cat`, run as the same user, failed with `Permission denied`.

## What I predicted and what happened

I expected a connection failure. Instead, the server answered with `404`. The server was still running and accepting connections; the problem only appeared when it tried to open the file. Python’s simple HTTP server reports that failed open as `404 File not found`, even though the file exists.

## What I learned

Linux applies one set of permissions: the owner’s if the process’s user owns the file, otherwise the group’s if the user is in that group, otherwise the permissions for others. I owned the file, so the missing owner read permission blocked me, although the group and others could still read it.

I could still list the file and restore the permission. Listing it does not require reading its contents, and `chmod` is allowed because I own the file, not because I had write permission.

The troubleshooting habit I took from this lab: **do not trust the status code alone. Check which user the process runs as, then check whether that user can read the file.**
