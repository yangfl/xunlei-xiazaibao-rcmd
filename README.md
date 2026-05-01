# rcmd — Reverse Engineering Analysis

迅雷下载宝 rcmd 后门，使用 [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) AI 全自动完成，deepseek-v4-pro[1m] 100.0k input, 18.7k output，花费 0.66 元。

MIPS32 big-endian remote command execution daemon found on embedded network devices. Uses Mongoose as its embedded HTTP server and AES-128-CBC to encrypt command traffic end-to-end.

## File Overview

| File | Description |
|------|-------------|
| `rcmd` | MIPS32 ELF binary (stripped, dynamically linked against uClibc) |
| `rcmd.i64` | IDA Pro 7.x database with 80+ functions renamed |
| `rcmd_client.py` | Python client to interact with a running rcmd instance |

## Architecture

```
                 Unix socket or TCP
  Client ──────────────────────────────► Mongoose HTTP server
                                              │
                                    ┌─────────▼──────────┐
                                    │  GET /remote_cmd   │
                                    │  ?cmd=<AES-hex>    │
                                    └─────────┬──────────┘
                                              │
                              ┌───────────────▼───────────────┐
                              │  AES-128-CBC decrypt          │
                              │  key: THUNDERxiaZAIbao        │
                              │  IV:  0x00*16                 │
                              └───────────────┬───────────────┘
                                              │
                              ┌───────────────▼───────────────┐
                              │  Blocklist check              │
                              │  (off_41D024)                 │
                              └───────────────┬───────────────┘
                                              │
                              ┌───────────────▼───────────────┐
                              │  popen(cmd, "r") + fread()    │
                              └───────────────┬───────────────┘
                                              │
                              ┌───────────────▼───────────────┐
                              │  AES-128-CBC encrypt output   │
                              │  → HTTP 200 (CORS headers)    │
                              └───────────────────────────────┘
```

## Key Functions (Renamed in IDA Database)

### Command Execution Chain
| Address | Name | Purpose |
|---------|------|---------|
| `0x402658` | `main` | Entry point, parses args, creates worker threads |
| `0x4021E0` | `handle_remote_cmd` | HTTP handler for `/remote_cmd` |
| `0x402094` | `process_remote_cmd` | Decrypt → blocklist check → execute → encrypt |
| `0x401CA8` | `shell_exec` | `popen(cmd, "r")` wrapper |

### AES Encryption
| Address | Name | Purpose |
|---------|------|---------|
| `0x401E58` | `aes_encrypt` | AES-128-CBC encrypt + hex encode |
| `0x401F88` | `aes_decrypt_hex` | Hex decode + AES-128-CBC decrypt |
| `0x401D30` | `bytes_to_hex` | Binary → hex string |
| `0x401DDC` | `string_to_hex` | Hex string → binary |

### Mongoose HTTP Server (Embedded)
| Address | Name | Purpose |
|---------|------|---------|
| `0x402358` | `mg_event_handler` | Mongoose event dispatcher |
| `0x405A14` | `mg_event_loop` | Main select()-based event loop |
| `0x409CE0` | `mg_request_handler` | Full HTTP request lifecycle |
| `0x4081A4` | `mg_serve_file` | Static file/CGI/directory serving |
| `0x409994` | `http_send_response` | HTTP response builder |
| `0x409588` | `http_log_access` | Apache-combined access log |
| `0x406F74` | `http_find_header` | Case-insensitive header lookup |
| `0x4063D8` | `http_status_text` | Status code → reason phrase |

### System
| Address | Name | Purpose |
|---------|------|---------|
| `0x402510` | `manage_pidfile` | PID file read/write + stale process kill |
| `0x401B7C` | `daemon_init` | Double-fork daemonize |
| `0x4024A0` | `print_usage` | Help text |

## Crypto Details

| Parameter | Value |
|-----------|-------|
| Algorithm | AES-128-CBC |
| Key | `THUNDERxiaZAIbao` (hardcoded at `0x40b40c`) |
| IV | 16 zero bytes |
| Padding | Zero-pad to 16-byte boundary (includes NUL terminator) |
| Wire format | Hex-encoded ciphertext in query string |

## CLI Usage

```
rcmd [-h] [-d] [-f] [-p pid_file] [-u prefix]
  -h       Show help
  -d       Debug mode (verbose logging)
  -f       Run in foreground (do not daemonize)
  -p file  PID file path (default: /var/run/rcmd.pid)
  -u prefix Unix socket path prefix (default empty)
```

Default listening socket: `unix:/tmp/nginx/socket/rcmd.sock`

## Python Client Usage

```bash
pip install pycryptodome

./rcmd_client.py <host> <port> <command...>

# Examples
./rcmd_client.py 192.168.1.1 8800 id
./rcmd_client.py 10.0.0.1 8800 "cat /etc/passwd"
```

## See Also

Full decompilation and cross-reference analysis available in the IDA Pro database (`rcmd.i64`).
