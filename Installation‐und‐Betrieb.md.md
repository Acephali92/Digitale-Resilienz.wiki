# Installation und Betrieb

Diese Dokumentation richtet sich an Personen, die das Toolkit lokal aufsetzen oder für ihre Gruppe hosten möchten. Die Architektur baut auf einem leichtgewichtigen Python/Flask-Stack auf und ist auf maximale Autarkie ausgelegt.

## Systemvoraussetzungen
- Python 3.9+
- Pip & Git
- Eine isolierte Umgebung (Virtual Environment) wird dringend empfohlen, um Systemkonflikte zu vermeiden.

## Sicherheitsarchitektur
Um Angriffen vorzubeugen, verzichtet das Projekt vollständig auf externe CDNs. Alle Assets (CSS, JS, Fonts) werden lokal ausgeliefert. Eine strenge Content Security Policy (CSP) blockiert die Ausführung von unsicherem Inline-Code und schützt vor Cross-Site-Scripting (XSS).

*Tipp für den produktiven Einsatz:* Achte beim Deployment darauf, das System hinter einem Reverse-Proxy (z. B. Traefik oder Nginx) zu betreiben und TLS zwingend zu erzwingen, um die Übertragungssicherheit zu garantieren.