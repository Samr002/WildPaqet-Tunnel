# WildPaqet Tunnel

Bash manager (`wildpaqet.sh`, v7.1, ~6k lines) for the [paqet](https://github.com/hanselime/paqet) raw-socket KCP tunnel (Kharej server <-> Iran client). Older `paqet-manager*.sh` are legacy versions; do not edit them. There is no web panel or frontend yet: the "UI" today is the interactive terminal menu plus a Telegram bot. Panel UI work is new code.

## Knowledge graph
- `graphify-out/GRAPH_REPORT.md` and `graph.json` hold the code graph. Read the report before searching raw files; query with `graphify path|explain "X"`.
- Refresh after code changes: `graphify update .` (no LLM needed).

## Layout of wildpaqet.sh
- Config/consts at top (lines ~28-60): `CONFIG_DIR=/etc/paqet`, `SERVICE_DIR`, `INSTALL_DIR=/opt/paqet`, `BACKUP_DIR`, defaults for KCP/MTU/buffers.
- Helpers: `print_*`, `validate_*`, `detect_*`, `get_public_ip`.
- Services: `configure_server`, `configure_client`, `manage_services`, `manage_single_service`, `get_service_details` (reads `/etc/paqet/*.yaml`, systemd units named `paqet-<name>`).
- Bulk ops, NAT/iptables, MTU tests, kernel optimization, install/update/uninstall.
- Telegram bot (~5071-5890): config in a sourced shell file (`BOT_TOKEN`, `CHAT_ID`, ...), watcher service.
- `main_menu` at the end is the entry point.

## Conventions
- Run as root on Linux with systemd; do not run the script locally to test. Check syntax with `bash -n wildpaqet.sh` and `shellcheck` if available.
- Uninstall must restore every system change the script makes; keep that symmetry when adding features.
- README exists in English and Persian (`README.fa.md`); update both.

## Panel UI development (guidance for new work)
- Keep the panel separate from `wildpaqet.sh` (e.g. a `panel/` dir) and have it read the same `/etc/paqet` configs and systemd services rather than duplicating logic.
- Never expose the secret key or bot token in the UI; bind to localhost or require auth.
