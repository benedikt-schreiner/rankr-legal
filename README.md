# RankR — Legal

Öffentlich gehostete Rechtstexte (Impressum, Datenschutzerklärung, Nutzungsbedingungen, Löschung von Daten, Support, Quellen & Lizenzen) für die RankR App, veröffentlicht per GitHub Action (Jekyll-Build + SFTP-Upload) auf dem Strato-Webspace.

Live: https://schreiner-apps.de/rankr-legal/

Struktur wie `travel-delta-legal`: je Dokument ein Ordner mit `de.md` und `en.md`.

**Wichtig:** Die In-App-Texte (Impressum, Datenschutz) liegen zusätzlich als Dart-Konstanten in
`rankr/app/lib/features/profile/domain/legal_texts.dart`. Bei Änderungen beide Stellen pflegen
und „Stand“ aktualisieren.

## Deployment

`.github/workflows/deploy.yml` baut die Seite bei jedem Push auf `main` (Jekyll,
`_config.yml` + `_config.deploy.yml` mit `url`/`baseurl`) und spiegelt `_site/` per SFTP in
`SFTP_REMOTE_DIR`. Lokal prüfen: `bundle install && bundle exec jekyll serve --config _config.yml,_config.deploy.yml`.

Repository-Secrets (Settings → Secrets and variables → Actions):

| Secret | Inhalt |
| --- | --- |
| `SFTP_HOST` | SFTP-Host des Webspace |
| `SFTP_USER` / `SFTP_PASSWORD` | SFTP-Zugangsdaten |
| `SFTP_REMOTE_DIR` | Zielordner relativ zum SFTP-Wurzelverzeichnis, z. B. `rankr-legal` |

`mirror --delete` löscht nur innerhalb von `SFTP_REMOTE_DIR`. Beim Deploy der Landingpage
(`schreiner-apps.de`) darf der Ordner `rankr-legal/` nicht überschrieben/gelöscht werden.
