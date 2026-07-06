# Status: cliproxyapi

Stand: 2026-07-06, 16:35 Uhr
Phase: active
Next: keine offenen Punkte — läuft stabil als systemd-Service, bei Bedarf weitere Upstream-Patches auf `fix/codex-error-classification` rebasen.

## Was das ist

Fork von [`router-for-me/CLIProxyAPI`](https://github.com/router-for-me/CLIProxyAPI)
(Upstream-Remote `upstream`, eigener Fork `Matthias319/CLIProxyAPI` als `origin`).
Go-Proxy-Server, der OAuth-CLI-Logins (Codex, Antigravity, Gemini, Claude, ...) auf
OpenAI/Gemini/Claude/Codex-kompatible APIs mappt — Grundlage für das Codex-Backend
(CDXN) in der Agent-Infra.

## Live-Deploy (läuft außerhalb des Repos!)

- systemd-Service `cliproxyapi.service`, aktiv seit 2026-06-10, verifiziert per
  `systemctl status` (PID 2706517, `active running`).
- Binary: `/usr/local/bin/cliproxyapi` (eigener Build, nicht aus diesem Checkout
  direkt deployed — Version 6.10.9, Commit `785b00c3`, gebaut 2026-05-07).
- Config: `/home/maetzgerlinux/.cli-proxy-api/config.yaml` (nicht `config.yaml` im
  Repo — das Repo enthält nur `config.example.yaml` als Template).
- Startkommando laut systemd: `/usr/local/bin/cliproxyapi -config /home/maetzgerlinux/.cli-proxy-api/config.yaml`

## Lokaler Stand vs. Upstream

- Checked-out Branch: `fix/codex-error-classification`, 1 Commit vor `upstream/main`
  (`4056c25 fix(codex): classify known upstream failures`).
- `main` (Fork-main) ist mit `upstream/main` synchron — keine Divergenz dort.
- Kein offener `git status`-Diff, nichts zu committen.

## Docs

- `README.md` / `AGENTS.md` sind größtenteils die generische Upstream-Doku
  (Build/Run/Architektur des Codebase) — für den echten lokalen Deploy-Pfad
  siehe diese Datei, nicht die generischen Docs.
