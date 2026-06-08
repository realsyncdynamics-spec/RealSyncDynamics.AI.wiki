# OpenClaw Gateway - Quick Reference

## Gateway Configuration

### Auth Mode
```powershell
openclaw config get gateway.auth.mode
```

### Token
```powershell
openclaw config get gateway.auth.token
```

### Gateway URL

**Without Token:**
```
ws://127.0.0.1:18789
```

**With Token (Query Parameter):**
```
ws://127.0.0.1:18789/?token=YOUR_TOKEN_HERE
```

---

## WebMCP (Chrome DevTools Protocol)

### Start Chrome with Debugging
```powershell
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
```

### Verify WebMCP Connection
```
http://127.0.0.1:9222/json/version
```

### WebMCP Configuration
```yaml
gateway:
  url: ws://127.0.0.1:18789
  auth: token

webmcp:
  host: 127.0.0.1
  port: 9222
```

---

## RealSyncDynamicsAI Agent Configuration

```yaml
agents:
  governance:
    enabled: true
  evidence:
    enabled: true
  ai_risk:
    enabled: true
  gdpr_scanner:
    enabled: true
  hermes:
    enabled: true

openclaw:
  gateway: ws://127.0.0.1:18789
  auth_mode: token

webmcp:
  host: 127.0.0.1
  port: 9222
```

---

## Architecture Overview

```
Claude Code
    |
    v
OpenClaw Gateway
    |
    v
WebMCP (Chrome CDP)
    |
    v
Governance OS Browser
    |
    v
RealSyncDynamicsAI Runtime
    |
    +-- GDPR Scanner
    +-- AI Risk Agent
    +-- Evidence Agent
    +-- Governance Agent
    +-- Hermes Agent
```

---

## Troubleshooting

### Gateway Connection Failed

1. Check auth configuration:
   ```powershell
   openclaw config get gateway.auth.mode
   ```

2. Verify WebMCP is running on port 9222:
   ```
   http://127.0.0.1:9222/json/version
   ```

3. Check gateway status:
   ```powershell
   openclaw status
   ```

### Token Authentication Issues

- Regenerate token:
  ```powershell
  openclaw config set gateway.auth.token <new_token>
  ```

- Verify token is set:
  ```powershell
  openclaw config list
  ```

- Restart agent runtime

---

## Important Note

> **Configuration Reference** — The YAML blocks above are example configurations for documentation purposes. For actual OpenClaw parameters, always use:
> - Local configuration: `openclaw config`
> - Official OpenClaw documentation
>
> This ensures your documentation stays synchronized with your actual runtime configuration.