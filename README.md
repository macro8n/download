# macro8n Downloads (Windows, macOS & Linux)

Repositório público oficial de distribuição do **macro8n — Auto Clicker & Macro Recorder** para **Windows, macOS e Linux**.

## Links diretos sempre atualizados (GitHub Releases)

| Plataforma | Instalador | Link Direto (Última Versão) |
|---|---|---|
| **Windows (Recomendado · Assinado)** | Microsoft Store | https://apps.microsoft.com/detail/9NBBMK69HR1T |
| **Windows (Instalador Direto)** | `.exe` (NSIS) | https://github.com/macro8n/download/releases/latest/download/macro8n-windows-setup.exe |
| **macOS** | `.dmg` | https://github.com/macro8n/download/releases/latest/download/macro8n-macos.dmg |
| **Linux (Universal)** | `.AppImage` | https://github.com/macro8n/download/releases/latest/download/macro8n-linux.AppImage |
| **Linux (Debian / Ubuntu)** | `.deb` | https://github.com/macro8n/download/releases/latest/download/macro8n-linux.deb |
| **Verificação SHA-256** | Checksums | [`SHA256SUMS.txt`](https://github.com/macro8n/download/releases/latest/download/SHA256SUMS.txt) |

Os metadados multiplataforma da última versão ficam em [`latest.json`](latest.json), lidos automaticamente pelo site oficial [macro8n.com](https://macro8n.com/).

## Como novas versões são publicadas

As compilações de **Windows, macOS e Linux** são geradas e publicadas automaticamente via **GitHub Actions** (`release.yml`) a partir do repositório fonte privado sempre que uma nova tag `v*.*.*` é criada (ou disparada manualmente), anexando os binários diretamente nas **GitHub Releases** (sem usar Git LFS) e atualizando `latest.json` + `SHA256SUMS.txt` nesta branch `main`.
