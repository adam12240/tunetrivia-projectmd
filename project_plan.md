# Project Plan – TuneTrivia 

## Egy mondatos értékajánlat
Interaktív zenei kvíz webalkalmazás, ami rövid előzetesek alapján kérdez dalokról és előadókról, összegyűjti a felhasználói viselkedésből származó statisztikákat (skip-ek, találatok), és megbízható, szerepalapú autentikációt, valamint offline cache-t és migrációs stratégiát biztosít — nem triviális a valós idejű pontozás, audio-előzetes kezelés és a hitelesített API-integrációk miatt.

## Képességek
| Képesség | Kategória | Komplexitás | Miért nem triviális? |
|---|---|---|---|
| Bejelentkezés és szerepkörök (JWT + Google OAuth) | Productization | M | Refresh token kezelés, role-based route védelem, és token refresh securely kliens-oldalon |
| Quiz játékmenet (rövid előzetes lejátszása, találat/skip) | Value | L | Hangklipek precíz időzítése, race condition kezelése, és score/leaderboard konzisztencia |
| Endless mód és progress logika (végtelen, nincs top progress bar) | Value | M | Megfelelő UX tervezés: végtelen módnál nem szabad megtéveszteni a felhasználót progress barral; session timeout és memória kezelés |
| Statisztikák és analitika (átlagos skip/műsorszám, napi aggregáció opcionálisan) | Value | L | Aggregálás, időzóna kezelés, hatékony lekérdezések (indexek), és a "average skips per song" számítása valós idejű/részben batch módon |
| Deezer / audio proxy és cache réteg | Productization | M | API korlátozások, CORS-proxy, cached preview-ek kezelése (CDN vagy lokális cache) |
| Adatmigrációk és DB verziókezelés (Flyway) | Productization | L | Migrációk megírása, roll-back stratégia, CI futtatás adatbázis változások előtt |
| Tesztelés és CI (unit + e2e) | Productization | M | End-to-end tesztek multimédia elemekkel és auth flow-val; stabil pipeline |

## A legnehezebb rész
Az audio-preview kezelés és a megbízható játékmenet (pontozás, skip logika) lesz a legnehezebb: rövid klipek pontos lejátszása, a kliens és szerver időzítéseinek összehangolása, és a hálózati késleltetések következtében fellépő versenyhelyzetek kezelése (például egyszerre több kérdésválasz). Emellett a statisztikák (pl. átlagos skip per song) hatékony aggregálása skálázódó adattárolás mellett nehéz lehet.

## Tech stack – indoklással
| Réteg            | Technológia | Miért ezt és nem mást?                                                                                                                        |
|------------------|---|-----------------------------------------------------------------------------------------------------------------------------------------------|
| UI               | React + Vite + CSS | Gyors fejlesztés, már meglévő kód és komponensek (App.jsx, Quiz.jsx). Komponensekre bontva fenntartható marad; Vite gyors HMR.                |
| Backend / logika | Spring Boot (Java) + Spring Security + JWT | A backend már Spring Boot, JPA és security konfigurációk léteznek; vállalati szintű stabilitás és érett eszközök.                             |
| Adattárolás      | PostgreSQL + Flyway migrációk | Relációs modell jól illik felhasználók, statisztikák és quiz-recordok kezeléséhez; Flyway a DB migrációk verziózására (CI-ben is futtatható). |
| Auth             | Google OAuth + JWT| Kényelmes felhasználói bejelentkezés, már vannak komponensek a frontendben; backend role-based védelme szükséges.                             |
| Proxy            | Deezer proxy | Zene previewek beszerzése                                                                                                                     |


## Ami kimarad (non-goals)
- Valós idejű multiplayer mód (ez egy jelentős komplexitásnövelő tényező lenne a szinkronizáció és állapotkezelés miatt)
- Google Adsense teljes integráció (ehhez ki kellene rakni a weboldalt egy publikus domainre, ami extra költség és konfiguráció)

## Ami még nem tiszta
- Elég lesz-e ez a szakdolgozatos szintű projektnek, vagy érdemes lenne még egy-két kisebb feature-t hozzáadni (pl. napi kihívás, achievement rendszer)

