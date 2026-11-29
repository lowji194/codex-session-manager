# Codex & Antigravity Session Manager

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4)](https://github.com/lowji194/codex-session-manager/releases)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB)](requirements.txt)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A Windows desktop workspace for managing your own Codex and Antigravity sessions, checking quota and maintaining encrypted local backups. Built with Python, pywebview and Microsoft Edge WebView2.

[Download](https://github.com/lowji194/codex-session-manager/releases) · [Build guide](scripts/PORTABLE_BUILD.md) · [Tiếng Việt](README-VI.md)

## Screenshots

| Codex | Antigravity |
| --- | --- |
| ![Codex](docs/screenshots/codex.png) | ![Antigravity](docs/screenshots/antigravity.png) |

![Rainmeter Quota AI](docs/screenshots/rainmeter-quota-ai.png)

## Capabilities

| Feature | Description |
| --- | --- |
| Session library | Save, search and restore local sessions |
| Quota dashboard | Codex session and seven-day quota; Antigravity model-group quota |
| Backup protection | Windows DPAPI encryption tied to the Windows user |
| Safe switching | Save the current session before restoring another; atomic file replacement |
| Automatic refresh | Five-minute quota refresh with a short-lived in-memory cache |
| Rainmeter | Optional Quota AI skin and desktop quota display |
| Portable builds | Windows x64 offline and lite distributions |

## Getting started

### Portable package

1. Select the appropriate archive from Releases.
2. Extract the entire archive to a writable folder.
3. Run CodexSessionManager.exe, keeping the bundled directories next to the executable.

| Package | Requirements |
| --- | --- |
| Offline | Includes Python and WebView2 Fixed Runtime; Internet is still required for online quota checks |
| Lite | Requires a compatible Microsoft Edge WebView2 Runtime already installed |

Windows 10/11 x64 is the intended platform. Codex and Antigravity must be installed separately.

### Run from source

Install Python 3.12 x64 and Microsoft Edge WebView2 Runtime. Clone the repository and run the standalone launcher:

```powershell
git clone https://github.com/lowji194/codex-session-manager.git
cd codex-session-manager
.\start-standalone.cmd
```

The launcher creates a project-local virtual environment. See [the portable build guide](scripts/PORTABLE_BUILD.md) for packaging and build dependencies.

## Typical workflow

1. Select the application you want to manage.
2. Review the current session and available quota.
3. Save your session locally before performing a change.
4. Select an existing backup and confirm restoration if required.
5. Review the application state after it restarts.

The tool manages existing authorized sessions. It does not create subscriptions, increase provider quotas or replace official sign-in.

## Configuration and data

| Setting | Purpose |
| --- | --- |
| CODEX_SESSION_MANAGER_DATA_DIR | Override the application's local data directory |
| CODEX_SESSION_MANAGER_QUOTA_TTL | Configure quota cache lifetime in seconds (minimum 60) |
| config.example.json | Template for optional local configuration |

Backups are stored in the application data directory (normally tool/backups). DPAPI-encrypted session material is not portable between Windows accounts. Names, email addresses and quota metadata may remain readable in local backup records. Do not publish backup files, local OAuth configuration or screenshots containing personal account details.

## Rainmeter integration

See [Rainmeter Quota AI](rainmeter/QuotaAI/README.md) for installation and skin configuration. The integration is optional; the desktop application can run independently.

## Verification and development

```powershell
python main.py --self-check
python -m unittest discover -s tests
```

The self-check is intended to verify local application readiness without reading live sessions. The tests cover core behavior, atomic file replacement, Antigravity quota handling and portable packaging. See the build guide for executable verification.

| Path | Responsibility |
| --- | --- |
| main.py | Desktop application and session management |
| web/ | WebView interface |
| scripts/ | Build and distribution tools |
| rainmeter/QuotaAI/ | Optional desktop skin |
| tests/ | Regression tests |

## Troubleshooting

- **Blank window:** check WebView2 installation and package layout.
- **Backup cannot be saved:** verify Modify permissions on the data folder, not just Write.
- **Quota unavailable:** check Internet access and account status; quota is provided by the corresponding service.
- **Restore fails:** retain the previous backup and inspect local errors before trying again.

## Security and limitations

Use the application only with accounts you own or are authorized to administer. Session changes can close and reopen the target application. Local encryption protects stored data under the current Windows account, not against malicious software running as that user. Provider authentication and quota interfaces can change.

## License

[MIT](LICENSE). This independent utility is not affiliated with OpenAI or Google.
