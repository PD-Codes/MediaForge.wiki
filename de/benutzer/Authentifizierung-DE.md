# Authentifizierung

> 🌐 [English](Authentication) · **Deutsch**

Die Authentifizierung ist **standardmäßig aktiviert**. Beim ersten Start wird das Admin-Konto über einen Setup-Token angelegt ([Erste Schritte](Erste-Schritte-DE)).

## Benutzer & Rollen

| Rolle | Rechte |
|---|---|
| **admin** | Alles — inkl. Einstellungen, Encoding, Benutzerverwaltung, Bibliothek-Verwaltung (Löschen/Umbenennen/Verschieben), Custom Paths, AutoSync-Verwaltung |
| **user** | Suchen, Downloads, eigene Favoriten, eigene Benachrichtigungen, Bibliothek ansehen/abspielen |
| **kids** | Wie *user*, aber altersbegrenzt und nur lesend: keine Downloads, kein Auto-Sync, kein Modul-Store, keine Modul-Einstellungen |

**Die Kinder-Rolle** ist eine Einschränkung, kein Rang unterhalb von *user*. Ein
Konto mit dieser Rolle sieht eine altersbegrenzte App und kann das nicht ändern
— es gibt keine PIN, weil es nichts zu verlassen gibt. Die Grenze ist die unter
**Einstellungen → Startseite → Kindermodus → Altersgrenze** gesetzte (Standard
6) und wird vom Server durchgesetzt, nicht vom Browser:

| Wo | Was passiert |
|---|---|
| Startseite | Titel über der Grenze fallen beim Bauen der Zeilen weg; die 18+-Quelle wird nie abgerufen |
| Suche | Die Erwachsenen-Quelle antwortet `403`; Treffer werden gegen die gecachte TMDB-Freigabe gefiltert |
| Erweiterte Suche | TMDB wird mit `certification.lte` abgefragt, die Paginierung ist also bereits begrenzt |
| Mediathek | Das Regal wird gegen die gecachte TMDB-Freigabe gefiltert |
| Wiedergabe | `/api/stream/start` verweigert die Datei selbst — auch ein kopierter oder geratener Pfad spielt nicht |
| Downloads | `/api/download` und Auto-Sync antworten mit `403` |
| Modul-Store, Modul-Einstellungen | Weiterleitung / `403` |

Sei dir im Klaren, was das kann und was nicht. Filtern kann nur beurteilen, wofür
TMDB eine Freigabe kennt, und **Titel ohne Freigabe werden bewusst gezeigt** —
alles Unbewertete zu entfernen würde die App auf einer Instanz ohne TMDB-Key
leeren, und eine leere App ist eine, für die man den Schutz abschaltet. Was
tatsächlich hält, sind die Verweigerungen in der Tabelle oben: die hängen von
keinerlei Metadaten ab.

Nicht zu verwechseln mit dem **Kindermodus** auf der Startseite: der ist für ein
*geteiltes* Konto, vor dem gerade ein Kind sitzt, wird von jedem betreten und
mit einer PIN verlassen. Die Rolle ist für ein Kind mit eigenem Login.

Benutzerverwaltung (anlegen, löschen, Rolle ändern) erfolgt durch Admins auf der Einstellungsseite. Regeln: Benutzername max. 64 Zeichen (`a–z`, `0–9`, `.`, `_`, `-`), Passwort min. 8 Zeichen. Das eigene Konto kann nicht gelöscht werden. Rollenänderungen greifen ohne Neuanmeldung (Session-Rolle wird alle 15 s aus der DB aktualisiert).

![Screenshot: Benutzerverwaltung](assets/auth-benutzerverwaltung.png)

## Sessions & Schutzmechanismen

- Sessions sind 24 h gültig (HTTPOnly, SameSite=Lax; Secure-Flag bei HTTPS).
- **Login-Rate-Limit:** max. 10 Login-Versuche pro Minute (optional Redis-Backend via `MEDIAFORGE_REDIS_URL`).
- **CSRF-Schutz** für Formulare; JSON-API-Routen verlangen `Content-Type: application/json`.
- Security-Header (CSP, X-Frame-Options DENY, nosniff, Referrer-Policy; HSTS bei HTTPS).
- Session-Fixation-Schutz: Session wird bei jedem Login neu erzeugt.
- Der Flask-Secret-Key liegt in `~/.mediaforge/.flask_secret` (Dateirechte 0600).

> **HTTPS:** Hinter einem TLS-Reverse-Proxy sollte `web_base_url` auf die `https://`-URL gesetzt oder `MEDIAFORGE_HTTPS=1` exportiert werden — sonst werden Session-Cookies nicht als „Secure“ markiert (die App loggt dann eine Warnung).

## SSO / OIDC

Single Sign-On über jeden OpenID-Connect-Provider (Keycloak, Authentik, Authelia, …). Konfiguration in *Einstellungen → SSO* oder per Env-Variablen:

| Einstellung | DB-Key | Env-Variable |
|---|---|---|
| SSO aktivieren | `web_sso` | `MEDIAFORGE_WEB_SSO` |
| Nur SSO (lokalen Login deaktivieren) | `web_force_sso` | `MEDIAFORGE_WEB_FORCE_SSO` |
| Issuer-URL | `oidc_issuer_url` | `MEDIAFORGE_OIDC_ISSUER_URL` |
| Client-ID | `oidc_client_id` | `MEDIAFORGE_OIDC_CLIENT_ID` |
| Client-Secret | `oidc_client_secret` | `MEDIAFORGE_OIDC_CLIENT_SECRET` |
| Anzeigename des Buttons | `oidc_display_name` | `MEDIAFORGE_OIDC_DISPLAY_NAME` |
| Admin-Benutzername | `oidc_admin_user` | `MEDIAFORGE_OIDC_ADMIN_USER` |
| Admin-Subject (`sub`-Claim) | `oidc_admin_subject` | `MEDIAFORGE_OIDC_ADMIN_SUBJECT` |

Hinweise:

- Die Discovery-URL wird automatisch aus der Issuer-URL gebildet (`<issuer>/.well-known/openid-configuration`); Scopes: `openid email profile`.
- Als **Redirect-URI** im Provider eintragen: `<Base-URL>/oidc/callback`.
- SSO-Benutzer werden beim ersten Login automatisch angelegt. Stimmt Benutzername oder `sub`-Claim mit `oidc_admin_user`/`oidc_admin_subject` überein, erhält der Benutzer Admin-Rechte.
- Änderungen an der SSO-Konfiguration erfordern einen **Neustart**.
- Bei **Force SSO** wird die lokale Login-Maske komplett deaktiviert.

## Externe API-Authentifizierung

Die `/api/v1/...`-Endpoints verwenden keinen Session-Login, sondern einen **API-Key** im `X-Api-Key`-Header. Der Key wird beim ersten Start automatisch generiert und kann in den Einstellungen eingesehen und neu generiert werden ([API-Referenz](API-Referenz-DE)).

## Betrieb ohne Authentifizierung

Intern existiert ein No-Auth-Modus (virtueller Admin), der Standard-Start aktiviert die Authentifizierung jedoch immer. Eine Instanz sollte niemals ohne Auth in nicht vertrauenswürdigen Netzen erreichbar sein.
