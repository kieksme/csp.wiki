**Customer Service Portal** · [Startseite](Home) · [Installation](installation) · [Konfiguration](configuration) · [Betrieb](operations)

---

# Customer Service Portal

Das Customer Service Portal bündelt Notfallkontakt, Operations-Team, Schichtplan, aktuelle Meldungen, Systemstatus, Hilfe und Chat in einer konfigurierbaren React-PWA. Eine gemeinsame Produktbasis versorgt eigenständige Kundenrepos über versionierte npm-Pakete. Frontend und Fastify-API werden pro Kunde getrennt betrieben.

## Einstieg nach Aufgabe

| Aufgabe                                                       | Dokumentation                                           |
| ------------------------------------------------------------- | ------------------------------------------------------- |
| Infrastruktur und Instanzstand                                | [Infrastrukturübersicht](infrastructure)             |
| Acme und NetCom BW betreiben                                  | [Coolify-Infrastruktur](infrastructure-coolify)      |
| Slack-Support installieren                                    | [Slack-Support](slack-support)                       |
| Thinkport-Hosting und Teams verstehen                         | [Thinkport-Infrastruktur](infrastructure-thinkport)  |
| Releases, Monitoring und Restore planen                       | [Lieferkette und Betrieb](infrastructure-operations) |
| Projekt verstehen                                             | [Architektur und Repository](architecture)           |
| Produkt lokal starten oder Kundeninstanz erstellen            | [Installation](installation)                         |
| Branding, Provider und Runtime einrichten                     | [Konfiguration](configuration)                       |
| Kundenportal auf GitHub Pages veröffentlichen                 | [Deployment](deployment)                             |
| Plugins auswählen und verwalten                               | [Plugins und CLI](plugins)                           |
| Eigenes Plugin entwickeln                                     | [Plugin-SDK](plugin-sdk)                             |
| Admin-Oberfläche, geschützte Admin-API und -Module einrichten | [Admin-Plugin](admin)                                |
| Prozesse, Ticketvorlagen und FAQ pflegen                      | [Inhalte](content)                                   |
| Sprache und Anrede (Sie/Du/Englisch) festlegen                | [Mehrsprachigkeit](i18n)                             |
| API integrieren und Chat-Streaming verstehen                  | [API-Referenz](api)                                  |
| Instanz betreiben und Pakete veröffentlichen                  | [Betrieb und Releases](operations)                   |
| Änderungen entwickeln und prüfen                              | [Entwicklung und Tests](development)                 |
| Datenflüsse und öffentliche Informationen verstehen           | [Sicherheit und Daten](security)                     |
| Backend für externe Agents öffnen                             | [MCP](mcp)                                           |
| Serviceportal mit einem MCP-Client verwenden                  | [MCP-Nutzeranleitung](mcp-client)                    |
| Portal für Browser-Agenten über WebMCP öffnen                 | [WebMCP](webmcp)                                     |
| Störungen eingrenzen                                          | [Fehlerbehebung](troubleshooting)                    |
| Dokumentation pflegen und ins Wiki spiegeln                   | [Dokumentation und Wiki](wiki)                       |

## Produktgrenzen

Die Standard-Module sind öffentlich. Die optionalen Support-Plugins für [Teams](teams-support) und [Slack](slack-support) schützen gespeicherte Chat-Gespräche über Entra-Anmeldung. Teamkontakte und Alert-Beschreibungen sind öffentlich lesbar. Provider-Schlüssel verbleiben im API-Service. Der Chat beantwortet Fragen anhand der Inhalte und Live-Quellen seiner Instanz; er legt keine Tickets an und verändert keine Alerts oder Schichten. Per WebMCP lesen Browser-Agenten dieselben öffentlichen Daten (standardmäßig an, abschaltbar); auch dabei werden keine Tickets angelegt.

`apps/demo` verwendet synthetische Daten. `apps/northstar` zeigt eine zweite Marke mit weniger Plugins. Die Kunden-Vorlage startet außerhalb des Demo-Modus und muss für ihre installierten Provider konfiguriert werden.

Die Dokumentation wird im Produktrepo unter `docs/` gepflegt. Das Wiki zeigt die Dokumentation des zuletzt gespiegelten Release-Tags; Änderungen auf `main` erscheinen dort erst bei der nächsten Veröffentlichung. Details zum Abgleich stehen unter [Dokumentation und Wiki](wiki).

Quellcode: [kieksme/csp](https://github.com/kieksme/csp). Lizenz: [GPL-3.0](https://github.com/kieksme/csp/blob/main/LICENSE).

- [Telegram-Support und Übernahme](telegram-support)

- [Chat, Spracheingabe und persönlicher Support](chat)
- [MCP-Server und MCP Apps im Chat](chat-mcp-apps)

- [Datadog: Cases, Health, Bereitschaften und OpenTelemetry APM](datadog)

- [Swetrix analytics](analytics)

- [Private KI-Provider über Tailscale](tailscale)
