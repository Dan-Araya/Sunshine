# Sunshine WebRTC Bridge

**Status:** 🚧 Early development

Rust-based WebRTC bridge to enable browser clients for Sunshine game streaming.

## Goals

- Enable streaming to web browsers without native client installation
- Low-latency WebRTC data channels for video/audio/input
- Mobile PWA support via progressive web app capabilities

## Building
```bash
cd plugins/webrtc-bridge
cargo build --release
```

## Architecture

This plugin acts as a bridge between:
- Sunshine's native GameStream protocol (UDP)
- WebRTC DataChannels (for browser clients)

## Roadmap

- [ ] Basic WebRTC peer connection
- [ ] WebSocket signaling server
- [ ] Video packet forwarding
- [ ] Audio packet forwarding  
- [ ] Input event handling (keyboard/mouse/gamepad)
- [ ] Browser client (moonlight-web)

## License

GPL-3.0 (matching Sunshine)
