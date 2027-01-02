# VarreduraPasta

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Windows desktop tool used by a QA and release team to close and distribute software builds. It scans the folder where closed builds land, checks each executable's version against the folder name convention, then runs the closing batch and copies the build to the network share, keeping an audit trail of every action.

The interface is in Portuguese. This is an internal tool written for a Brazilian team, and the code, docs and commit messages follow that.

## What it does

- Scans the closed-builds folder and validates each project: the folder name defines the expected `FileVersion` and `ProductVersion` of `Autcom.exe` and the companion DLLs.
- Runs each project's closing batch (`comandosCMD_FechamentoArquivos.bat`) in the background, with a queue of up to two at a time and progress per project.
- Copies only the project's ZIPs to the network share, after showing origin and destination and validating every ZIP by SHA-256 in a temporary area of the destination.
- Smoke-tests a build: syncs the ZIPs to a test folder, runs the copy batch, opens `Autcom.exe` and tries the test login, then closes it and reports whether the login worked, failed or was inconclusive.
- Monitors the model database scripts folder and shows what is pending or changed, with a shared ledger so a script marked as done by one operator disappears for everyone.
- Audits the SQL structure against the model database (read-only parsing), listing differences and suggesting fixes.
- Searches the SVN log, shows the latest build of each Jenkins job, writes a monthly audit log and keeps a local learning profile of validated projects. Nothing is sent to any API or to the internet.
- Checks whether a newer version of the tool is available.

## Validation rules

- A folder named `379.48.2.30.74.150.90` expects `FileVersion` `48.02.30.74` (parts 2 to 5) and `ProductVersion` `02.30.74.150` (parts 3 to 6).
- Essential file groups: `Autcom.exe`; `AutcomTinta.exe` or `AutcomTinta.dll`; `libAutban.dll`, `libAutban.exe` or `AutBan.exe`; `libAuttin.dll`, `libAuttin.exe` or `Auttin.exe`.
- Folders ending in `_CLOUD` are Cloud projects, the rest are Local.
- Closing and copying are blocked when a ZIP name does not match the file inside it, when a ZIP is corrupt, or when the versions diverge.

## Before copying

Confirm the project is Local or Cloud, check that the status is `OK`, review `FileVersion`, `ProductVersion` and the `Autcom.exe` size, and confirm that the validation screen shows the expected origin and destination. After the action, check `Auditoria > Logs` for the result.

## Stack

- Python 3 with Tkinter, single-window desktop application.
- PyMySQL (model database) and sqlglot (SQL parsing) are the only third-party packages, both bundled into the executable.
- PyInstaller (`VarreduraSistema.spec`) produces the portable build.
- Jenkins REST API. The Jenkins password is stored in the Windows Credential Manager, never in `settings.json`.
- Windows shared folders for the builds and for the shared operator ledger.

## Running, testing and building

```powershell
python main.py
python -m unittest discover -s tests -t .
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\build_release.ps1
```

The build script runs the checks and the tests, then produces the portable folder, the distribution ZIP and the SHA-256 file.

## Data and configuration

The package is portable: copy the folder and run the executable, with no installer and no administrator rights. Configuration, logs and the learning database live in `%LOCALAPPDATA%\VarreduraSistema`; nothing leaves the machine. In a network share, start it through `Iniciar_VarreduraSistema.bat`, which copies the current version to the local profile so a new version can be published while operators are using the tool.

## Tests

49 `unittest` modules under `tests/` cover scanning, version parsing, closing, copy, Jenkins, the SQL audit, the shared ledger, secret storage and the update check.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). The format follows Keep a Changelog and the project uses semantic versioning.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Felipe Augusto dos Santos.
