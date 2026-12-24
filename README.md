# MotorPortalIndex

Tymczasowa strona „Wkrótce” pod adresem **motorportal.pl**, wyświetlana do czasu startu portalu
(główny projekt: repozytorium `MotorPortal`).

Granatowe tło, w środku przygaszone logo. Po najechaniu kursorem (na telefonie po dotknięciu,
z klawiatury przez Tab) logo się rozjaśnia, pojawia się fioletowa poświata i zaproszenie do powrotu.

## Pliki

| Plik | Opis |
|---|---|
| `index.html` | Cała strona (style i skrypt w środku, czcionki z Google Fonts) |
| `logo.webp` | Logo 1200 px dla współczesnych przeglądarek |
| `logo.png` | To samo logo dla starszych przeglądarek |

## Wdrożenie (Cloudflare Pages)

Projekt Pages podpięty do tego repozytorium, gałąź `main`:

- *Framework preset:* None
- *Build command:* puste
- *Build output directory:* `/`

Każdy push na `main` automatycznie podmienia stronę. Domeny `motorportal.pl` i `www.motorportal.pl`
dodane w zakładce *Custom domains* projektu.

Po starcie portalu domenę przepinamy w Cloudflare na VPS, a ten projekt Pages usuwamy.
