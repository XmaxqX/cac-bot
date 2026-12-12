# campus a college Claim-Bot

Bookmarklet, das in der Artikelverwaltung von campus a college alle 500 ms (einstellbar, min. 250 ms) nach neuen ausstehenden Texten sucht
und sie claimt (= Bearbeiten-Seite öffnen).

**Installieren:** GitHub-Pages-Seite dieses Repos öffnen und den Button in die Lesezeichenleiste ziehen.

Regeln: kein Schloss · nur Version 1, 3 und 5 · keine gesperrten IKB-Honorartexte · 0 Goldsterne (Profil-Check) · keine Schulkollegen (Standard: HTL Spengergasse) ·
max. 1 offen · Monatszähler mit Hinweis bei 100.

**Claude-Feedback:** Nach jedem Claim schreibt Claude ein kurzes Feedback zum Text ins Panel.
API-Key wird im Panel eingetragen und nur im Browser (localStorage) gespeichert – nie im Repo.

- `bot.js` – der Bot
- `index.html` – Pages-Seite, baut daraus das Lesezeichen
