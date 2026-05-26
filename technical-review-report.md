# Technical Review - Wochenaufgabe 8

## Datum und Zeitrahmen

- Datum: 26.05.2026
- Start: 13:00
- Ende: 15:01
- Dauer: 121 Minuten

## Teilnehmer

| Rolle | Name |
| --- | --- |
| Moderator | Sribriddhi Banerjee |
| Reviewer Backend | Bastian Baulmann |
| Reviewer Frontend | Philip Röttgen |
| Protokoll | Sebastian Herrmann |
| Externer Reviewer | Florian Blum |

## Ziel und Fokus des Reviews

Ziel des Reviews ist es, einen begrenzten, aber kritischen Ausschnitt von DermaTrack technisch zu bewerten. Der Fokus liegt auf Komponenten, die für Zugriffsschutz, Kernfunktionalität und Datenkonsistenz besonders wichtig sind. Da DermaTrack Gesundheits- und Trackingdaten verarbeitet, wurden vor allem Authentifizierung, Session-Handling, Diary-Logik und Mapping zwischen API-DTOs und Datenmodell betrachtet.

Nicht das gesamte Projekt wurde gleich detailliert reviewed. CI/CD, Statistik und weitere UI-Komponenten wurden nur am Rand berücksichtigt. Für das eigentliche Review wurden bewusst zentrale und risikobehaftete Stellen priorisiert.

## Auswahl des Projektquellcodes

### Backend

| Komponente | Pfad | Grund der Auswahl |
| --- | --- | --- |
| Authentifizierung | `backend/src/main/java/de/dermatrack/backend/auth/service/AuthService.java` | Sicherheitskritischer Code für Registrierung, Login, Refresh Token Rotation und Logout. |
| JWT-Verarbeitung | `backend/src/main/java/de/dermatrack/backend/auth/jwt/JwtService.java`, `backend/src/main/java/de/dermatrack/backend/auth/jwt/JwtFilter.java` | Entscheidet, ob Requests als authentifiziert gelten. Fehler wirken direkt auf Zugriffsschutz. |
| Diary-Service | `backend/src/main/java/de/dermatrack/backend/diary/service/DiaryService.java` | Kernfunktionalität der Anwendung; verwaltet Gesundheits-/Trackingeinträge pro User. |
| Diary-Mapping | `backend/src/main/java/de/dermatrack/backend/diary/api/mapper/DiaryEntryMapper.java` | Komplexes Mapping zwischen verschachteltem API-Payload und flachem Entity-Modell. |
| Diary-Entity | `backend/src/main/java/de/dermatrack/backend/diary/model/DiaryEntry.java` | Persistenzmodell für sensible Daten, inklusive Constraints und Validierungen. |

### Frontend

| Komponente | Pfad | Grund der Auswahl |
| --- | --- | --- |
| Auth-BFF | `frontend/src/app/api/auth/_utils.ts` | Setzt und löscht Auth-Cookies, leitet Auth-Anfragen an das Backend weiter. |
| Auth-Routen | `frontend/src/app/api/auth/login/route.ts`, `refresh/route.ts`, `logout/route.ts`, `session/route.ts` | Zentrale Schnittstelle zwischen Browser, Cookies und Backend-Auth. |
| Route Guard | `frontend/src/proxy.ts`, `frontend/src/lib/auth-route-guard.ts` | Steuert Zugriff auf geschützte Seiten anhand des Auth-Status. |
| Session Recovery | `frontend/src/lib/session-aware-fetch.ts` | Führt automatischen Refresh bei 401 aus und beeinflusst alle geschützten API-Aufrufe. |
| Daily Tracking Flow | `frontend/src/components/templates/daily-tracking/utils.ts`, `frontend/src/services/diary/index.ts` | Wichtiger Nutzerfluss für Erstellen und Laden von Diary-Einträgen. |

## Review-Kriterien

| Kriterium | Bedeutung im Review |
| --- | --- |
| Codequalität | Ist der Code lesbar, konsistent und verständlich strukturiert? |
| Wartbarkeit | Sind Änderungen an Feldern, Regeln oder APIs ohne hohe Fehlergefahr möglich? |
| Security | Werden Authentifizierung, Tokens, Cookies und Zugriffsschutz sicher umgesetzt? |
| Datenkonsistenz | Werden fachliche Regeln wie "ein Diary-Eintrag pro User und Datum" konsistent eingehalten? |
| Testbarkeit | Sind kritische Pfade durch Unit-, Integrations- oder E2E-Tests abgesichert? |
| Frontend-Backend-Vertrag | Stimmen Validierung, Statuscodes und Datenmodelle zwischen Frontend und Backend überein? |
| Fehlerbehandlung | Werden Fehler kontrolliert, nachvollziehbar und mit passenden Statuscodes behandelt? |
| Datenschutz | Werden sensible Gesundheitsdaten sparsam verarbeitet und nicht unnötig geloggt? |

## Review-Methode

Verwendet wurde ein Code Review mit Walkthrough. Dabei wurden die wichtigsten Flows schrittweise nachvollzogen: Login/Refresh/Logout, Zugriff auf Diary-Einträge und Mapping eines Daily-Tracking-Payloads in das Backend-Modell.

Diese Methode passt zum Projektumfang, weil sie konkrete Risiken im Code sichtbar macht, ohne den Aufwand einer formalen Inspektion zu erzeugen. Zusätzlich wurde eine kurze Checkliste genutzt, um Security, Wartbarkeit, Fehlerbehandlung und Testbarkeit systematisch zu betrachten.

## Ergebnisse des Reviews

### Positive Beobachtungen

- `AuthService` trennt Registrierung, Login, Refresh und Logout klar voneinander.
- Refresh Tokens werden im Backend persistiert und bei Nutzung rotiert bzw. widerrufen.
- `JwtFilter` authentifiziert nur, wenn das Access Token gültig ist und der User noch existiert.
- Diary-Zugriffe sind in wichtigen Methoden user-scoped, z. B. `findByIdAndUserId`, `findAllByUserId` und `deleteByIdAndUserId`.
- `DiaryEntry` enthält eine Unique Constraint für `user_id` und `entry_date`.
- `DiaryEntryMapper` kapselt die Transformation zwischen API-DTOs und Entity an einer zentralen Stelle.
- Frontend-Cookies für Access und Refresh Token werden in `setAuthCookies` als `httpOnly` und in Produktion als `secure` gesetzt.
- `sessionAwareFetch` versucht bei 401 genau einmal einen stillen Refresh und verhindert parallele Refresh-Aufrufe.
- Es existieren Tests für Auth, JWT, Diary-Service, Diary-Controller, Mapper, Frontend-Auth und Session-Verhalten.

### Kritische Beobachtungen und Risiken

| Komponente | Beobachtung | Bewertung | Maßnahme |
| --- | --- | --- | --- |
| Backend Auth | Die Passwortregeln sind im Frontend strenger als im Backend. `RegisterRequest.java` prüft vor allem Länge, das Frontend verlangt zusätzlich Groß-/Kleinbuchstaben, Zahl und Sonderzeichen. | Direkte API-Aufrufe können schwächere Passwörter registrieren als die UI erlaubt. | Backend-Validierung an Frontend-Policy angleichen und Tests ergänzen. |
| Backend Auth | `JwtService.parseAccessToken` und `parseRefreshToken` fangen alle Exceptions und geben `null` zurück. | Einfach zu nutzen, aber Ursachen wie abgelaufenes Token oder falsche Signatur sind schwer unterscheidbar. | Intern differenzierter loggen, ohne Tokenwerte auszugeben. |
| Diary-Service | `createForUser` verhält sich als Upsert: Bei existierendem Datum wird aktualisiert statt ein Konflikt gemeldet. | API-Semantik ist unklar, da die Controller-Dokumentation einen 409-Konflikt nennt. | Entscheiden: echtes Create mit 409 oder bewusstes Upsert; Dokumentation und Tests anpassen. |
| Diary-Service | `updateForUser` kopiert sehr viele Felder manuell. | Wartungsrisiko: Neue Felder können leicht vergessen werden. | Mapping/Update-Logik vereinfachen oder in klar getrennte Hilfsmethoden auslagern. |
| Diary-Service | Beim Update wird nicht explizit geprueft, ob das neue Datum schon von einem anderen Eintrag desselben Users belegt ist. | Mögliche Datenbank-Constraint-Verletzung statt kontrollierter API-Fehler. | Vor dem Speichern `existsByUser_IdAndEntryDateAndIdNot` nutzen und 409 behandeln. |
| Diary-Mapping | `DiaryEntryMapper` enthält viel Detailwissen ueber alle Tracking-Unterbereiche. | Zentrale Stelle ist gut, aber die Methode ist umfangreich und bei Modell-Änderungen anfällig. | Mapping nach Bereichen strukturieren, z. B. Psyche, Contact, Nutrition, Care, Health, Symptoms. |
| Frontend Auth | `proxy.ts` nutzt den Cookie `dermatrack_auth` als Login-Indikator für Routing. | Geeignet für UX, aber kein echter Sicherheitsnachweis. Bei veraltetem Cookie kann die UI inkonsistent wirken. | Cookie klar als UI-State behandeln und Backend weiterhin als Sicherheitsinstanz verwenden. |
| Frontend Logout | In `frontend/e2e-tests/auth.spec.ts` ist ein Test für Netzwerkfehler beim Logout auskommentiert und als Bug beschrieben. | Bekannter Edge Case: Auth-State kann bei Netzwerkabbruch inkonsistent bleiben. | Logout-Fehlerfall beheben und Test aktivieren. |
| Daily Tracking | `buildDiaryEntryInput` übernimmt keine `id`, obwohl `createDiaryEntry` anhand einer `id` zwischen POST und PUT unterscheidet. | Bearbeitung bestehender Einträge hängt indirekt am Backend-Upsert. | Klären, ob Updates per PUT oder per Datum-Upsert erfolgen sollen; Payload entsprechend anpassen. |
| Fehlerbehandlung | Datenbankkonflikte wie Unique-Constraint-Verletzungen werden nicht spezifisch behandelt. | Fachliche Konflikte können als 500 statt 409 erscheinen. | Handler für Datenintegritätsfehler ergänzen. |

## Abgeleitete Maßnahmen

| Priorität | Maßnahme | Nutzen |
| --- | --- | --- |
| Hoch | Backend-Passwortpolicy an Frontend-Regeln angleichen. | Einheitliche Security-Regeln unabhängig vom Zugriffskanal. |
| Hoch | Diary-Create-Verhalten festlegen: Create mit 409 oder bewusstes Upsert. | Klare API-Semantik und bessere Testbarkeit. |
| Hoch | Duplicate-Date-Prüfung in `updateForUser` ergänzen. | Verhindert unkontrollierte Datenbankfehler. |
| Hoch | Logout-Netzwerkfehler im Frontend beheben und E2E-Test aktivieren. | Stabileres Session-Verhalten für Nutzer. |
| Mittel | `DiaryService.updateForUser` und `DiaryEntryMapper` in kleinere Abschnitte strukturieren. | Bessere Wartbarkeit bei neuen Tracking-Feldern. |
| Mittel | Fehlerbehandlung für Datenintegritätsfehler einführen. | Passendere Statuscodes und konsistentere API-Fehler. |
| Mittel | Freitext-, Listen- und URL-Felder im Diary-Modell stärker begrenzen. | Bessere Datenqualität und geringeres Missbrauchsrisiko. |
| Mittel | JWT-Parsing intern differenzierter protokollieren. | Besseres Debugging ohne Preisgabe sensibler Token. |
| Niedrig | Veraltete oder auskommentierte Code-/Testteile bereinigen. | Bessere Lesbarkeit und weniger Missverständnisse. |

## Gelernte Best Practices

- Sicherheitsregeln gehören ins Backend, nicht nur ins Frontend.
- Ein API-Endpunkt sollte eindeutig zwischen Create, Update und Upsert unterscheiden.
- User-Scoping muss serverseitig passieren, nicht nur über die UI.
- Mapping-Code sollte zentral, aber nicht unübersichtlich gross sein.
- Bekannte Bugs sollten nach dem Fix als Regressionstest aktiviert werden.
- Fehler sollten mit passenden Statuscodes und einheitlichem Format beantwortet werden.
- Sensible Gesundheitsdaten sollten sparsam geloggt und klar validiert werden.

## Gesamtfazit

Der betrachtete Code ist insgesamt gut strukturiert und zeigt bereits wichtige Sicherheits- und Qualitätsmaßnahmen. Besonders positiv sind die getrennte Auth-Logik, die Refresh-Token-Rotation, user-scoped Diary-Zugriffe und die vorhandenen Tests.

Die wichtigsten Verbesserungen betreffen die Konsistenz zwischen Frontend und Backend, insbesondere bei Passwortvalidierung und Diary-Speichersemantik. Außerdem sollten bekannte Edge Cases im Logout-Flow und mögliche Datenbankkonflikte gezielt abgesichert werden. Insgesamt bietet der ausgewählte Review-Ausschnitt einen sinnvollen Fokus auf Kernfunktionalität, Security und Wartbarkeit.
