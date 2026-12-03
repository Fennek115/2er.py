# doser

HTTP flood / WAF stress tester in Go — for testing your own infrastructure.

> **Only use against targets you own or have explicit written authorization to test.**

---

## Features

- **Worker pool** — persistent goroutines with shared, tuned HTTP transport (connection reuse, no per-request handshake)
- **User-Agent rotation** — 10 real-browser UAs (Chrome, Firefox, Safari, mobile, Edge)
- **Cache-busting** — random `?_cb=<token>` forces every request past CDN cache to the real origin
- **XFF spoofing** — rotates `X-Forwarded-For`, `X-Real-IP`, `CF-Connecting-IP` to test if your WAF rate-limits by header vs. real TCP IP
- **Jitter** — random per-request delay to simulate distributed traffic patterns
- **Duration mode** — run for N seconds (`-dur`) instead of counting waves
- **Live stats** — req/s display updated every 200 ms, SIGINT shows final summary
- **HTTP code breakdown** — final line shows `429×N 403×M` counts, not just a binary error flag

---

## Build

```bash
go build -o doser doser.go
```

## Usage

```
./doser -g <url> [flags]

  -g <url>      GET target
  -p <url>      POST target
  -d <data>     POST body

  -t N          worker pool size (default 200)
  -loop N       requests per worker; 0 = unlimited (default 1)
  -dur N        run for N seconds, overrides -loop

  -ua           rotate User-Agent
  -bust         append random cache-buster query param
  -xff          spoof X-Forwarded-For / X-Real-IP / CF-Connecting-IP
  -jitter N     max random delay per request in ms
  -all-codes    report all non-200 HTTP status codes
```

## Examples

```bash
# 30-second sustained test, full evasion
./doser -t 200 -dur 30 -ua -bust -xff -g 'https://my-site'

# Test if WAF rate-limits by real IP or by X-Forwarded-For header
./doser -t 100 -dur 20 -xff -g 'https://my-site'
# → no 429 despite high load = WAF trusts XFF header (misconfiguration)

# Simulate distributed traffic (jitter 0–500ms per goroutine)
./doser -t 300 -dur 60 -ua -bust -jitter 500 -g 'https://my-site'

# Full realistic attack — all evasion techniques, 2 minutes sustained
./doser -t 500 -dur 120 -ua -bust -xff -jitter 300 -all-codes -g 'https://my-site'
```

See `GUIA-doser.md` for the full testing methodology and WAF hardening guide.
