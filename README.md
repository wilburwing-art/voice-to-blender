# voice-to-blender

Voice-driven 3D production workflow. Voice capture → transcription → Claude → Blender MCP → rendered output.

Builds on top of [blender-mcp-mac-setup](../blender-mcp-mac-setup) (host setup) to add the automated testing loop, workflow scripts, and reproducible test scenes.

## Scope

- **In:** workflow runner, voice frontend options (system dictation, Whisper), test scripts against public demo files (Classroom, Junk Shop), Poly Haven asset fetching patterns, evaluation harness for voice-command accuracy.
- **Out:** the host MCP install (lives in `blender-mcp-mac-setup`), custom Blender addons, commercial asset packs.

## Status

Planning. Run `/ultraplan` from this directory to start.
