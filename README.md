# Mozilla/Coqui TTS Plugin for OVOS or Neon

[![Status: Archived](https://img.shields.io/badge/status-archived-lightgrey)](https://github.com/OscillateLabsLLC/.github/blob/main/SUPPORT_STATUS.md)

> [!WARNING]
> **This repository is archived and gets no more updates, including security fixes.**
> It is a fork of [NeonGeckoCom/neon-tts-plugin-mozilla_remote](https://github.com/NeonGeckoCom/neon-tts-plugin-mozilla_remote). Use the upstream plugin, or [ovos-tts-plugin-coqui](https://github.com/OpenVoiceOS/ovos-tts-plugin-coqui) if you want the plugin to load the model itself. Published releases stay installable, but they get no fixes.

TTS Plugin for Remote Mozilla or Coqui Text-to-Speech. Note that this module requires a local or remote API server to be available.

Need to set up a Coqui server? Check out [this actively maintained Coqui fork](https://github.com/idiap/coqui-ai-TTS).

Looking for a Coqui plugin that also loads the model? Check out [ovos-tts-plugin-coqui](https://github.com/OpenVoiceOS/ovos-tts-plugin-coqui)

## Configuration

using mycroft.conf

```json
"tts": {
    "module": "mozilla_remote",
    "mozilla_remote": {
      "api_url": "http://0.0.0.0:5002/api/tts"
    }
}
```

Using neon.yaml

```yaml
tts:
  module: mozilla_remote
  mozilla_remote: { "api_url": "http://0.0.0.0:5002/api/tts" }
```

## Usage

Standalone usage

```python
from tts_plugin_mozilla_remote import MozillaRemoteTTS

engine = MozillaRemoteTTS(config={"api_url": "http://0.0.0.0:5002/api/tts"})
engine.get_tts("hello world", "test.wav")
```
