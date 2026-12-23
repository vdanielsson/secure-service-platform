# Runbook: local HTTP service not responding

For the Python practice server on `127.0.0.1:8000`, serving `~/service-practice`.

## 1. Request the page

```bash
curl -i --max-time 5 http://127.0.0.1:8000/
echo "exit code: $?"
```

| Result | Meaning | Next step |
| --- | --- | --- |
| Exit `7`, could not connect | No connection was accepted | Step 2 |
| Exit `28`, timed out | No response in time | Step 3 |
| `404 File not found` | The server answered but could not serve the path | Check the path and [file permissions](../learning/local-file-permission-troubleshooting.md), then step 4 |
| `200 OK`, unexpected content | The server answered with something else | Step 4 |
| `200 OK`, expected content | The service works | None |

## 2. Is anything listening?

```bash
ss -ltnp
pgrep -af http.server
cat ~/server.log
```

- **No process:** start the server (see below).
- **Listening on another port:** stop that process with `kill <PID>`, then start the server on port `8000`.

## 3. Is the process stopped?

```bash
ss -ltn 'sport = :8000'
ps -o pid,stat,args -C python3
```

State `T` means the process is paused. Resume it with `kill -CONT <PID>`. If it is not paused, read the log, then stop it and start it again.

## 4. Is it serving the right directory?

```bash
ls -l /proc/<PID>/cwd
```

It should point to `~/service-practice`. If not, stop the process and start the server again.

## Start the server

```bash
cd ~/service-practice
nohup python3 -u -m http.server 8000 --bind 127.0.0.1 > ~/server.log 2>&1 &
```

This replaces the previous log, so read or copy it first.

## Verify

Repeat step 1. Expect `200 OK` and `Hello from my first local service`.
