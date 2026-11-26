# Stapsgewijze inleiding tot het mobiele framework Ionic

📖 **Lees de tutorial: [https://stahe.github.io/nl-ionic-etape-par-etape-oct-2026/](https://stahe.github.io/nl-ionic-etape-par-etape-oct-2026/)**

Deze cursus leert u hoe u een **mobiele** app bouwt met het framework [Ionic](https://ionicframework.com) 9, in combinatie met [Angular](https://angular.dev) 22 en [Capacitor](https://capacitorjs.com) 8: een Android-app waarvan de schermen **op de telefoon** worden gerenderd op basis van JSON-gegevens van een server. Het is een webapp (HTML, CSS, TypeScript) die Capacitor verpakt tot een Android-app – dezelfde code draait ook in een browser.

Hij volgt de opzet van de cursus [Stapsgewijze inleiding tot het mobiele framework Flutter](https://stahe.github.io/nl-flutter-etape-par-etape-sept-2026/) (en van de cursussen over [React](https://stahe.github.io/nl-react-etape-par-etape-sept-2026/), [Vue.js](https://stahe.github.io/nl-vuejs-etape-par-etape-sept-2026/) en [Angular](https://stahe.github.io/nl-angular-etape-par-etape-sept-2026/)): dezelfde server, dezelfde schermen, geschreven in de Ionic-stijl, voor een smartphone.

| Flutter-cursus | Ionic-cursus |
|---|---|
| de taal Dart | TypeScript |
| de Flutter-engine rendert elke pixel | webcomponenten met een native uiterlijk (Material Design op Android), getoond door de WebView van de telefoon |
| widgets, een methode `build()`, `setState` | Angular-componenten, HTML-templates, signals (`signal`, `computed`, `effect`) |
| `InheritedWidget`, provider (`ChangeNotifier`) | Angular dependency injection, services met signals |
| `Form` en `FormField` | reactieve formulieren van Angular |
| go_router, `ShellRoute` + `NavigationBar` | Angular-router, `ion-tabs`, guards van het type `CanActivateFn` |
| `Future`, `Stream` | `Promise`, `Observable` (RxJS), `resource()` |
| `shared_preferences` | `@capacitor/preferences` |
| een HTTP-client die cookies afhandelt (op de telefoon) | `HttpClient`; op de telefoon zet de plug-in CapacitorHttp de cookie en stuurt hem terug |

De server blijft echter ongewijzigd: het is de JSON-server voor de app **RdvMedecins** die al wordt gebruikt door de clients in Flutter, React, Vue.js en Angular.

## De aanpak: veel korte voorbeelden, daarna een casus

De cursus is opgebouwd rond **25 korte voorbeelden**, elk gericht op één enkel concept, die dezelfde nummers hebben (en dezelfde schermen tonen) als die in de cursussen over Flutter, React, Vue.js en Angular. Ze vormen samen één Ionic-project: slechts één opdracht `npm install`, gevolgd door `npm start`; het voorbeeld kiest u in het menu van de app (of via de URL ervan: http://localhost:8100/ex05).

| Hoofdstuk | Inhoud | Voorbeelden |
|---|---|---|
| Aan de slag | een project met Ionic + Angular + Capacitor, Ionic-componenten, signals en berekende eigenschappen, templates (`@if`, `@for`), gebeurtenissen, alle veldtypen, een reducer, validatie, reactieve formulieren, opmaak (pipes, `Intl`) | 01–09 |
| Componenten | invoer (`input`), uitvoer (`output`, `model`), content projection (`ng-content`, `ng-template`), een generieke array, levenscyclus, dependency injection, directives en animaties, bevestigingsvenster (`AlertController`) | 10–16 |
| Routing | de router van Angular met Ionic: routes, parameters, `ion-tabs`, lazy loading, 404-pagina's, guards | 17–18 |
| Asynchrone bewerkingen en gedeelde toestand | `Promise`, `Observable`, asynchrone generatoren, timers, debouncing, verouderde antwoorden (`switchMap`), `resource()`, signal-services, `@capacitor/preferences`, donkere modus | 19–20 |
| Internationalisering | JSON-woordenboeken, parameters, meervouden (`Intl.PluralRules`), datums, bedragen, gelokaliseerde kalender (`ion-datetime`) | 21 |
| De server: een blackbox | installatie van de JSON-server, zijn API, 48 voorbeelden met `curl`, wat er verandert voor een mobiele client | – |
| Communiceren met de server | `HttpClient`, de ontwikkelproxy, het serveradres (emulator, telefoon, web), CapacitorHttp en de tokencookie, een API-toegangslaag, een view model, servergegenereerde fouten gekoppeld aan velden | 22–25 |

Elk voorbeeld wordt gepresenteerd met zijn volledige code, regel voor regel toegelicht, en schermafbeeldingen van de uitvoering (automatisch gegenereerd door [Playwright](https://playwright.dev)-scripts, in de map `captures/`).

## De server: een blackbox

De server is de NestJS-server uit de vorige lessen, waarvan de controllers **JSON** teruggeven. Deze les behandelt hem als een **blackbox**: we installeren hem, bestuderen zijn API en bevragen hem met `curl` – maar we hoeven zijn code niet te lezen (die is meegeleverd en toegelicht voor wie nieuwsgierig is).

- Alle fouten hebben hetzelfde formaat: `{ "statusCode": 409, "cle": "ERRORS. LOGIN_TAKEN", "params": {...}, "fields": {...} }` — **sleutels** voor vertaling, nooit echte tekst;
- authenticatie via een JWT-token in een `httpOnly`-cookie: in de browser bewaart de browser hem; op de telefoon handelt de plug-in CapacitorHttp hem af;
- een „testmodus" voor de CAPTCHA, zodat u de API met `curl` kunt bevragen (en schermafbeeldingen automatisch kunt genereren).


## De casus: de Ionic-client van RdvMedecins

Een complete applicatie voor het **maken van afspraken bij een medische praktijk**, met **alle** bestanden opgesomd en toegelicht.

- **Modern Ionic en Angular**: standalone componenten, signals, een applicatie zonder Zone.js, de nieuwe control flow in templates, `inject()`, een functionele HTTP-interceptor, guards van het type `CanActivateFn` en een gelaagde architectuur (API-toegang, toestand, UI).
- **Drie rollen**: `ADMIN` (beheert artsen en cliënten), `DOCTOR` (plant afspraken in en annuleert ze), `USER` (de patiënt: maakt afspraken voor zichzelf, beheert zijn account).
- **Privacy**: een patiënt ontvangt nooit de namen van andere patiënten – de server stuurt ze niet mee.
- **De volledige schermtoestand zit in de URL**: `/agenda?idMedecin=1&jour=2026-10-13&reserver=7`; op een telefoon sluit de knop Terug het boekingsvenster; op het web werken F5 en Vorige/Volgende.
- **Validatie aan de serverzijde**: formulieren tonen de door de API teruggegeven fouten onder elk veld; optimistische vergrendeling, dubbele namen, reeds gebruikte login...
- **Sessie**: hersteld bij het opstarten (`GET /api/auth/moi`), verlopen wordt op één plaats afgehandeld (antwoord 401, in de interceptor).
- **Geschikt voor mobiel**: uitschuifmenu (`ion-menu`), op grote schermen altijd zichtbaar (`ion-split-pane`), lijsten in plaats van tabellen.
- **Frans / Engels**, ook de kalender.
- **Uitrol**: de gecompileerde webversie, geserveerd door de JSON-server zelf, en de Android-app (APK).

## Inhoud van de repository

```
exemples_ionic/            de 25 korte voorbeelden (één enkel Ionic-project)
rdvmedecins-nestjs-json/   de JSON-server van RdvMedecins (de "blackbox")
rdvmedecins_ionic/         de Ionic-client voor de casus
```

De map `android/` van elk project wordt niet meegeleverd: ze wordt aangemaakt door `npx cap add android` (zie de cursus).

## Technologieën

Ionic 9 · Angular 22 · Capacitor 8 · TypeScript 6 · RxJS 7 · @capacitor/app · @capacitor/preferences · ionicons · Playwright (schermafbeeldingen) · aan de serverzijde: NestJS 10 · TypeORM · MySQL 8 / MariaDB · Passport JWT · svg-captcha

## Vereisten

- De basisbeginselen van TypeScript en Angular, behandeld in de cursussen [Inleiding tot TypeScript aan de hand van voorbeelden](https://stahe.github.io/typescript-sept-2026/) en [Stapsgewijze inleiding tot het Angular-framework](https://stahe.github.io/angular-etape-par-etape-sept-2026/); de gebruikte concepten worden echter in de loop van de voorbeelden herhaald.
- Node.js 24 (of 22.22.3 en hoger, vereist door Angular CLI 22), Visual Studio Code met de extensies Angular Language Service en Ionic, Chrome, Android Studio (voor de Android SDK en de emulator) of een Android-telefoon; een MySQL-server (bijv. Laragon onder Windows) voor de JSON-server. Installatie-instructies staan in de cursus.

## Auteur

Deze cursus, de voorbeelden, de Ionic-client en de aanpassing van de JSON-server zijn geschreven door **Claude**, de AI van [Anthropic](https://www.anthropic.com) (oktober 2026), in opdracht van **Serge Tahé**.
