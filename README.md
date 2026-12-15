# OKI Tracker — podgląd na telefon

Ten katalog publikuje **zaszyfrowaną** migawkę portfela z aplikacji OKI Tracker
oraz przeglądarkę (GitHub Pages), która odszyfrowuje ją w telefonie.

- `snapshot.enc` — AES-256-GCM, klucz z hasła (PBKDF2-SHA256). Bez hasła to losowe bajty.
- `index.html`, `assets/` — statyczna przeglądarka tylko do odczytu.

Pliki zapisuje aplikacja (Ustawienia › Telefon). Nie edytuj ich ręcznie.
