# Netgear R6220 Unauthenticated RCE

Proof-of-concept exploit for an unauthenticated remote code execution vulnerability in the Netgear R6220 router.

## Vulnerability

The R6220's `mini_httpd` web server fails to enforce authentication when the query string contains `currentsetting.htm`. The `vpn_connect` action in `setup.cgi` passes the `policy_name` parameter directly into a `system()` call without sanitization, allowing arbitrary command injection.

**Chain:** authentication bypass → `setup.cgi` → `vpn_connect` → command injection → `telnetd`

## Demo

## Usage

```
python3 exploit.py <target_ip> [port]
```

- `target_ip` — IP address of the router (default: `192.168.1.1`)
- `port` — HTTP port (default: `80`)

The exploit starts `telnetd` on the target. On success, connect with:

```
nc <target_ip> 23
```

## Requirements

- Python 3
- `requests` (`pip install requests`)
