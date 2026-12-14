# Codex & Antigravity Session Manager

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4)](https://github.com/lowji194/codex-session-manager/releases)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB)](requirements.txt)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A Windows desktop workspace for managing your own Codex and Antigravity sessions, checking quota and maintaining encrypted local backups. Built with Python, pywebview and Microsoft Edge WebView2.

[Download](https://github.com/lowji194/codex-session-manager/releases) · [Build guide](scripts/PORTABLE_BUILD.md) · [Tiếng Việt](README-VI.md)

![Codex & Antigravity Session Manager overview](docs/screenshots/cover-4x3.png)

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

## Interface and provider behavior

The web interface in web/ communicates asynchronously with the Python backend through window.pywebview.api. Windows uses the edgechromium WebView2 backend. Codex and Antigravity are separate provider views.

- The sidebar selects the provider. Plan, session status and quota use distinct visual badges.
- Quota bars represent the remaining percentage; colors reflect consumption. A zero balance is shown in red, including the seven-day window.
- Saved sessions can be searched by name or email. Keyboard navigation supports selecting rows with Enter/Space and moving with arrow keys.
- Restore, delete and sign-out require confirmation. The compact layout supports narrow windows and reduced-motion preferences.
- The 1.1 interface introduced translucent pastel surfaces, compact overview strips, animated provider tabs and a dedicated confirmation dialog.
- Refresh occurs every five minutes while the window is visible; returning to the window refreshes when due.

### Antigravity quota

| Group | Windows shown |
| --- | --- |
| Gemini | GEM 5H / GEM 7D |
| Other models | 3P 5H / 3P 7D |

The application displays the returned remaining percentage for current and saved sessions. Missing values are shown as unavailable rather than assumed to be 100%. The current-session label is separate from quota availability. Manual Refresh bypasses the cache. Optional OAuth configuration for credential refresh is described in config.example.json; keep personal configuration outside Git and release archives.

### Portable package details

The documented 1.2.0 offline Windows x64 package is extracted as a complete directory. Keep _internal and WebView2Runtime with CodexSessionManager.exe. Windows must have the .NET Framework components required by pythonnet/WinForms. If the target application runs elevated, an equally privileged process may be necessary; avoid elevation otherwise.

The offline package includes its runtime, but network access remains necessary for live quota. Lite uses the installed WebView2 Runtime. Neither distribution bundles Codex or Antigravity accounts.

The GitHub Actions build workflow creates ZIP artifacts for manual runs and version tags; see [portable build instructions](scripts/PORTABLE_BUILD.md). Artifacts and published releases are distinct.

```powershell
.\CodexSessionManager.exe --self-check --report "$env:TEMP\session-manager-check.json"
```

### Backup storage and quota lifecycle

- The default backup directory is tool/backups; Antigravity backups are in its antigravity subdirectory.
- The data directory override is CODEX_SESSION_MANAGER_DATA_DIR. The first run can migrate older .csm files from the former local application-data backup directory without overwriting existing files.
- .csm files contain Windows DPAPI-protected session material. Name, email and quota metadata may remain readable for listing.
- .agy backups contain encrypted Antigravity session/scope data, not conversations, cookies, project files or caches.
- DPAPI decryption is tied to the Windows user who created the backup.
- Quota is fetched from the provider using the authorized session; Codex may refresh its own expired session through its application server. Refreshed backups are encrypted again.
- Quota results are cached in RAM for five minutes by default. CODEX_SESSION_MANAGER_QUOTA_TTL changes the cache lifetime (minimum 60 seconds). Manual synchronization bypasses the cache.
- The app does not depend on 9router or the Rainmeter Cache.json file.

### Safe state transitions and recovery

| Operation | Protection |
| --- | --- |
| Restore | Back up the current session before replacing it |
| Save again | Keep the newest backup for the same account; write it before removing duplicates |
| Sign out | Back up before clearing local session state |
| Provider restart | Close the relevant application before updating files, then reopen it |
| Failed Antigravity update | Restore the previous credential/scope state |
| Interrupted write | Temporary file followed by atomic replacement |
| Windows file lock | Retry replacement up to six times (about 1.55 seconds); preserve the old file on failure |

The application requires Modify permission on the backup directory and its files. Write alone may not permit atomic replacement and can result in WinError 5.

### Rainmeter behavior

The optional skin uses the JSON CLI bridge. Its current switching workflow remains Codex-oriented for compatibility, while the desktop application has separate provider views. The skin can display quota information and request an authorized local session switch; the application skips an already-active session and backs up before changing it. Refer to [the skin guide](rainmeter/QuotaAI/README.md).

## License

[MIT](LICENSE). This independent utility is not affiliated with OpenAI or Google.

## Support the project

If this project is useful, consider starring the repository, reporting issues or supporting ongoing development.

---

## ☕ Buy me a coffee

If you find this project useful, consider buying me a coffee to support its maintenance and development. Thank you!

<div align="center">
<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/header-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/header-light.svg?lang=en" alt="Support open source" width="100%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=banh-mi"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/banh-mi-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/banh-mi-light.svg?lang=en" alt="Treat a banh mi – 10,000 VND" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=ca-phe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/ca-phe-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/ca-phe-light.svg?lang=en" alt="Buy a coffee – 25,000 VND" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=pho"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/pho-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/pho-light.svg?lang=en" alt="Treat a bowl of pho – 50,000 VND" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=bua-an"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/bua-an-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/bua-an-light.svg?lang=en" alt="Treat a nice meal – 100,000 VND" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=tuy-tam"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/tuy-tam-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/tuy-tam-light.svg?lang=en" alt="Custom support" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/footer-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/footer-light.svg?lang=en" alt="VietQR, PayPal and USDT" width="100%"></picture></a>
</div>
