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

## Gruppen & Berechtigungen

Drei feste Rollen haben keine Mitte: Um jemanden Downloads freigeben zu lassen, musste man ihn zum Admin machen — womit er auch die Einstellungen, den Modul-Store und jedes andere Konto bekam.

Eine **Gruppe** bündelt zwei Dinge, die ohnehin immer zusammen auftraten: einen Satz **Berechtigungen** (`library.read`, `queue.write`, `settings.admin`, …) und einen **Bibliotheks-Bereich** — welche Bibliotheksorte ihre Mitglieder überhaupt sehen dürfen. Das in einem Objekt zu halten ist Absicht; getrennt hätte jede Frage „warum sieht die Person den Ordner nicht?“ zwei Anlaufstellen, und die laufen auseinander.

Gruppen werden unter **Einstellungen → Authentifizierung → Gruppen & Berechtigungen** verwaltet, direkt neben der Benutzerliste.

### Eingebaute Gruppen

`admin`, `user` und `kids` existieren als **eingebaute** Gruppen passend zu den drei Rollen. Sie lassen sich nicht umbenennen, bearbeiten oder löschen: Sie legen app-weit fest, was die Rollen bedeuten, die Dekoratoren verlassen sich darauf, und sie aus der Oberfläche heraus zu ändern würde einem Admin erlauben, sich aus genau der Einstellungsseite auszusperren, die das repariert.

`kids` ist eine Einschränkung, kein Rang. Auffällig ist das Fehlen von `adult.view` — die Altersschranke ist als Berechtigung ausgedrückt statt als weiterer über die Routen verstreuter Vergleich auf den Rollennamen.

### Wie sie zusammenwirken

Die wirksamen Berechtigungen eines Benutzers sind die **Vereinigung** aus der eingebauten Gruppe seiner Rolle und jeder eigenen Gruppe, in der er ist. Damit kommen Gruppen rein additiv hinzu: Beim Upgrade verliert niemand Zugriff, und `admin_required` funktioniert unverändert weiter, weil `admin` weiterhin den Platzhalter hält.

Beim Bibliotheks-Bereich ist es umgekehrt: Ein **ausdrücklicher Bereich schlägt den Platzhalter**. Jeder Benutzer ist in einer eingebauten Gruppe mit Bereich `*` — würde der Platzhalter einfach gewinnen, wäre Scoping dauerhaft tot. Sobald eine der Gruppen konkrete Orte nennt, ist der Benutzer auf deren Vereinigung beschränkt. Admins werden nie beschränkt: Wer eine Bibliothek nicht sieht, kann sie auch nicht reparieren.

Eine Berechtigung, die dieser Build nicht kennt, wird beim Speichern **verworfen**, nicht gespeichert: Eine Berechtigung, die nichts prüft, sieht in der Oberfläche gewährt aus und tut nichts — so hält man ein Konto für eingeschränkt, das es nicht ist.

Jede Gruppenänderung landet im [Audit-Log](Audit-Log-DE).

### Bibliotheks-Bereich

Der **Bereich** einer Gruppe nennt die Bibliotheksorte, die ihre Mitglieder sehen dürfen: `default` für das Download-Verzeichnis oder die ID eines eigenen Pfads. Der Gruppen-Editor listet sie mit Namen auf, damit sich niemand IDs merken muss — ein Bereich, der einen nicht existierenden Ort nennt, sieht konfiguriert aus und schränkt nichts ein.

Durchgesetzt wird an den Engstellen statt pro Route, denn nur so bleibt es richtig, wenn Routen dazukommen:

* `/api/library` und `/api/library/overview` lassen Orte außerhalb des Bereichs weg — **auch aus den Zählern**. Alles zu zählen und nur einen Teil zu zeigen ist genau der Weg, auf dem eine „eingeschränkte“ Ansicht das verrät, was sie verbergen sollte.
* `lib_resolve_library_file()` — die eine Antwort auf „darf der Aufrufer diese Datei anfassen?“, genutzt von Löschen, Umbenennen, Medieninfo, den eBook- und Comic-Routen sowie der Upscale-Warteschlange — lehnt Pfade außerhalb des Bereichs ab. Hintergrund-Worker rufen mit `scoped=False` auf: Sie haben keine Sitzung, und ein Upscale-Job darf nicht scheitern, weil das Konto, das ihn eingereiht hat, später eingeschränkt wurde.
* `_resolve_media_path()` des Players wendet es ebenfalls an. „In der Bibliothek nicht sichtbar, aber per Pfad trotzdem abspielbar“ ist keine Einschränkung.

Das Scannen bleibt bewusst unbeschränkt. Der Index muss die ganze Bibliothek abdecken, unabhängig davon, wer gerade angemeldet ist; dort zu filtern würde den Cache von der Sitzung abhängig machen, die ihn gefüllt hat.
