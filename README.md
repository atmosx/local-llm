# Local LLM llama.cpp LaunchAgents for macOS

This repository provides `llama.cpp` server configurations for per-user macOS LaunchAgents, plus a `llama-swap` configuration for selecting models through one endpoint.

## Available LaunchAgents

| File | Label | Model | Alias | Port |
| --- | --- | --- | --- | --- |
| `launchd/com.local.llama-qwen3.8-27b.plist` | `com.local.llama-qwen` | `ggml-org/Qwen3.8-27B-GGUF:Q4_K_M` | `qwen3.8-27b` | `9931` |
| `launchd/com.local.llama-qwen3.6-35b-a3b.plist` | `com.local.llama-qwen3.6-35b-a3b` | `lmstudio-community/Qwen3.6-35B-A3B-GGUF:Q4_K_M` | `qwen3.6-35b-a3b` | `9933` |
| `launchd/com.local.llama-qwen3.5-9b.plist` | `com.local.llama-qwen3.5-9b` | `lmstudio-community/Qwen3.5-9B-GGUF:Q4_K_M` | `qwen3.5-9b` | `9931` |
| `launchd/com.local.llama-devstral.plist` | `com.local.llama-devstral` | `lmstudio-community/Devstral-Small-2-24B-Instruct-2512-GGUF:Q4_K_M` | `devstral-small-2-24b` | `9931` |
| `launchd/com.local.llama-chatterbox.plist` | `com.local.llama-tts` | `LiquidAI/LFM3-Audio-2B-GGUF:Q8_0` | `lfm3-greek-tts` | `9932` |

## Model switching with llama-swap

`llama-swap/llama-swap.yaml` defines `qwen3.6-35b-a3b`, `qwen3.8-27b`, and `qwen3.5-9b` behind a single OpenAI-compatible endpoint. Install `llama-swap` at `/opt/local/bin/llama-swap`, then edit the YAML: replace `/Users/YOU/models/` with your GGUF paths, set the server `--host` addresses, and replace `sk-local-REPLACE_ME` with a private API key. The backend ports start at `9940`; the example frontend listens on `192.168.102.67:9292`.

`llama-swap/com.local.llama-swap.plist` is a **ProgramArguments fragment**, not a complete LaunchAgent. Embed it in a valid plist (with a `Label` and `RunAtLoad`), fix the `-config` path to point to `llama-swap/llama-swap.yaml`, and adjust `-listen` to your address. Install and load it using the LaunchAgent steps below. Use the frontend URL and a model alias in your client; do not run standalone agents for the same models concurrently unless you intend to use additional memory. Keep the YAML private because it contains the API key.

## Prerequisites

Install `llama` using MacPorts before proceeding:

```
$ sudo port install llama.cpp
```

- macOS with `launchd`
- `llama.cpp` installed, with the executable at `/opt/local/bin/llama`
- Access to the Hugging Face model repositories used below
- The IP address `192.168.x.x` assigned to a network interface on the Mac

Confirm the executable and IP address before installing:

```bash
test -x /opt/local/bin/llama && /opt/local/bin/llama --version
ifconfig | grep 'inet 192.168.x.x'
```

If the executable or IP address differs, update the corresponding values in the property list below.

## Install the LaunchAgent

Create the LaunchAgents directory if necessary:

```bash
mkdir -p ~/Library/LaunchAgents
```

Copy the desired `.plist` file from `launchd/` (or create `~/Library/LaunchAgents/com.local.llama-qwen3.5-9b.plist`) and update `--host` and the API-key setting before loading it. The 3.6 agent uses `--api-key-file`: create the referenced key file with restricted permissions and update its path.

For example, using `launchd/com.local.llama-qwen3.5-9b.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.local.llama-qwen3.5-9b</string>

    <key>ProgramArguments</key>
    <array>
        <string>/opt/local/bin/llama</string>
        <string>server</string>
        <string>--ctx-size</string>
        <string>65536</string>
        <string>--parallel</string>
        <string>1</string>
        <string>--n-predict</string>
        <string>16384</string>
        <string>--flash-attn</string>
        <string>on</string>
        <string>--gpu-layers</string>
        <string>all</string>
        <string>-hf</string>
        <string>lmstudio-community/Qwen3.5-9B-GGUF:Q4_K_M</string>
        <string>--alias</string>
        <string>qwen3.5-9b</string>
        <string>--metrics</string>
        <string>--reasoning-preserve</string>
        <string>--host</string>
        <string>192.168.x.x</string>
        <string>--port</string>
        <string>9931</string>
        <string>-lv</string>
        <string>2</string>
        <string>--image-min-tokens</string>
        <string>1024</string>
        <string>--api-key</string>
        <string>REPLACE_WITH_API_KEY</string>
    </array>

    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>ProcessType</key>
    <string>Interactive</string>

    <key>StandardOutPath</key>
    <string>/tmp/llama-qwen3.5-9b.stdout.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/llama-qwen3.5-9b.stderr.log</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/opt/local/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
    </dict>
</dict>
</plist>
```

Restrict access because the property list contains the API key, then validate it:

```bash
chmod 600 ~/Library/LaunchAgents/com.local.llama-qwen3.5-9b.plist
plutil -lint ~/Library/LaunchAgents/com.local.llama-qwen3.5-9b.plist
```

Load the service:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.llama-qwen3.5-9b.plist
```

The initial model download can take some time. Follow the logs to monitor progress:

```bash
tail -f /tmp/llama-qwen3.5-9b.stderr.log /tmp/llama-qwen3.5-9b.stdout.log
```

## Verify the Service

Inspect the LaunchAgent:

```bash
launchctl print gui/$(id -u)/com.local.llama-qwen3.5-9b
```

Test the OpenAI-compatible models endpoint from a machine that can reach the Mac:

```bash
curl --fail --silent --show-error \
  -H 'Authorization: Bearer REPLACE_WITH_API_KEY' \
  http://192.168.x.x:9931/v1/models
```

Metrics are available at:

```text
http://192.168.x.x:9931/metrics
```

## Service Management

Restart the service after changing its configuration:

```bash
launchctl kickstart -k gui/$(id -u)/com.local.llama-qwen3.5-9b
```

Stop and unload it:

```bash
launchctl bootout gui/$(id -u)/com.local.llama-qwen3.5-9b
```

Load it again:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.llama-qwen3.5-9b.plist
```

## Updating the Configuration

After editing the property list, validate and reload it so `launchd` sees all changes:

```bash
plutil -lint ~/Library/LaunchAgents/com.local.llama-qwen3.5-9b.plist
launchctl bootout gui/$(id -u)/com.local.llama-qwen3.5-9b 2>/dev/null || true
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.llama-qwen3.5-9b.plist
```

## Troubleshooting

- **`Bootstrap failed: 5: Input/output error`**: the agent may already be loaded. Run `bootout`, then `bootstrap` again.
- **The process repeatedly exits**: inspect both files in `/tmp/llama-*.log` and verify the command-line options are supported by the installed `llama.cpp` version.
- **Cannot bind the address**: confirm `192.168.x.x` is assigned to the Mac, or change `--host` to the correct address. Use `127.0.0.1` for local-only access or `0.0.0.0` for all interfaces.
- **Clients cannot connect**: check the macOS firewall, network routing, port `9931`, and whether the server is listening with `lsof -nP -iTCP:9931 -sTCP:LISTEN`.
- **Model access fails**: verify the repository names, network access, available disk space, and any Hugging Face credentials required for the models.

## Security Notes

- Never commit or publish a real API key. This README intentionally uses a placeholder.
- Anyone who has the key and can reach the listening address can call the server.
- Prefer `127.0.0.1` if remote access is unnecessary.
- Restrict inbound access to port `9931` to trusted hosts or networks.
- Rotate any key that has been accidentally shared.

## Uninstall

Unload the LaunchAgent and remove its property list:

```bash
launchctl bootout gui/$(id -u)/com.local.llama-qwen3.5-9b 2>/dev/null || true
rm ~/Library/LaunchAgents/com.local.llama-qwen3.5-9b.plist
```

The log files in `/tmp` are temporary and may be removed separately if desired.

