# Fantasy Development Guide

## Commands

- **Build**: `go build ./...`
- **Test all**: `task test` or `go test ./... -count=1 -timeout=30m`
- **Test single**: `go test -run TestName ./package -v`
- **Lint**: `task lint` or `golangci-lint run`
- **Lint fix**: `task lint:fix`
- **Format**: `task fmt` (uses `gofumpt`, not `gofmt`)

## Style Notes

- Prefer `cmp.Or` for defaults
- Struct tags `json`, `description`, `enum` drive schema generation
- `charm.land/x/vcr` for HTTP test recording (not go-vcr)

## Project Layout

- `/` — Core package `fantasy`: Provider, LanguageModel, Agent, Content, Tool, errors, retry
- `/providers/{openai,anthropic,google,bedrock,azure,openrouter,openaicompat,vercel,kronk}`
- `/object` — Typed structured outputs: `object.Generate[T]`, `object.Stream[T]`
- `/schema`, `/jsonrepair` — JSON schema generation and repair utilities
- `/providertests` — Integration tests with VCR cassettes in `testdata/`

## Testing

- Env vars: `FANTASY_<PROVIDER>_API_KEY`, loaded from `.env` via godotenv
- VCR recorder injected as `http.Client` transport

---

# Sunshine Game Streaming Setup (mm-saas 192.168.2.227)

## Current State (Saved: 2025-04-17)

### Sunshine Configuration
- **Version**: v0.23.1 running natively on host (not in containers)
- **Web UI**: https://localhost:47990 (requires SSH tunnel: `ssh -N -L 47990:localhost:47990 james@192.168.2.227`)
- **Credentials**: username `sunshine`, password `sunshine123`
- **Encoder**: nvenc (H.264, HEVC, AV1 all functional)
- **Capture method**: x11 with output_name = 0
- **Controller**: x360 → ds4 (testing DS4 mode for Xbox controller compatibility)

### Service Setup
- Service file: `/etc/systemd/system/sunshine.service`
- Wrapper script: `/usr/local/bin/sunshine-display-wrapper.sh` (sets DISPLAY=:0 and XAUTHORITY)
- Auto-start on boot: enabled

### GPU/Display
- **NVIDIA L4 GPU** (compute card) doing all rendering via NVENC
- Display output through ASPEED BMC
- Physical display :0 has full NVIDIA hardware acceleration

### Elden Ring EAC Bypass Status
**Game Location**: `~/.steam/steam/steamapps/common/ELDEN RING/Game/`

**Files Modified**:
1. ✅ `steam_appid.txt` - Contains `1245620` (enables Steam integration when bypassing EAC)
2. ✅ `EasyAntiCheat_backup/` - EAC folder renamed (prevents EAC from loading)
3. ✅ `start_protected_game.exe` - Copy of game executable (83MB, launches game directly)
4. ✅ `start_protected_game.exe.bak` - Original EAC launcher (3.8MB, backed up)
5. ✅ `eldenring.exe` - Original game executable (83MB)

**How the bypass works**:
- Steam launches `start_protected_game.exe` (thinking it's the EAC launcher)
- Actually runs `eldenring.exe` directly (bypassing EAC)
- `steam_appid.txt` ensures Steam overlay and integration still work
- EAC doesn't initialize because its folder is renamed
- Game runs in offline mode only (no multiplayer)

### Network Ports
- TCP: 47989 (HTTP), 47990 (HTTPS), 27014-27050, 50050
- UDP: 47998-48000 (video), 48010 (RTSP), 27000-27030, 3478, 4379, 4380, 50000-50003

### Connection Status
- Moonlight client successfully pairs and connects
- Desktop streaming: working
- Steam Big Picture: working
- Elden Ring: ✅ Working! (Manual EAC bypass with Xbox controller)

### EAC Bypass Method (WORKING: Manual bypass)

**How it works**:
- `start_protected_game.exe` is replaced with a copy of `eldenring.exe` (83MB)
- `EasyAntiCheat` folder renamed to `EasyAntiCheat_backup` (prevents EAC loading)
- `steam_appid.txt` contains `1245620` (enables Steam integration)
- Steam launches the "protected" game but actually runs the game directly

**Files in Game directory** (`~/.steam/steam/steamapps/common/ELDEN RING/Game/`):
```
eldenring.exe              - Main game executable (83MB)
start_protected_game.exe   - Copy of eldenring.exe (EAC bypass)
start_protected_game.exe.bak - Original EAC launcher (3.8MB, backed up)
EasyAntiCheat_backup/      - Renamed EAC folder
steam_appid.txt            - Contains "1245620"
```

**Note**: er-patcher-2 was tested but caused issues. Manual bypass works reliably.

### Controller Setup

**Important**: For proper controller mapping in Elden Ring, use **Xbox 360 controller** (`gamepad = x360` in sunshine.conf), not DS4.

- Xbox layout shows correct button prompts (A, B, X, Y instead of PlayStation symbols)
- Moonlight connects and streams at 30-60fps
- Input lag is minimal with NVIDIA NVENC hardware encoding

### Known Issues

**Moonlight Mac + Xbox Controller Bug (RT trigger mouse drift)**
- **Problem**: When using an Xbox One controller via USB with Moonlight Mac, pressing RT (right trigger) causes the mouse cursor to drift upward continuously
- **Hardware**: Xbox One controller connected via USB cable
- **Root cause**: Moonlight Mac client translates controller inputs into mouse events before sending to Sunshine
- **Server config tried**: `gamepad = x360`, `mouse = false` - does not fix the issue
- **Client settings tried**: 
  - ✅ "Force gamepad #1 always connected" - enabled
  - ⬜ "Enable mouse control with gamepads" - disabled
  - Result: Still drifts, but "feels a bit better"
- **Status**: Unresolved - this appears to be a client-side issue with how macOS/Moonlight handles Xbox controller input

**Next steps to try**:
1. Switch Sunshine to `gamepad = ds4` (may change how Moonlight processes input)
2. Check if controller is detected directly on server via USB passthrough
3. Try different USB port or Bluetooth connection
4. Check macOS System Preferences > Game Controllers for any mouse emulation settings

**Historical: Moonlight iOS Controller Bug**
- Similar issue exists on iOS/iPadOS (github.com/moonlight-stream/moonlight-ios/issues/124)

### Commands for Testing
```bash
# Check Sunshine logs
ssh james@192.168.2.227 tail -f ~/.config/sunshine/sunshine.log

# Verify game files
ssh james@192.168.2.227 ls -la ~/.steam/steam/steamapps/common/ELDEN\ RING/Game/

# Launch Steam from SSH
ssh james@192.168.2.227 DISPLAY=:0 steam

# Restart Sunshine after config changes
ssh james@192.168.2.227 sudo systemctl restart sunshine
```
