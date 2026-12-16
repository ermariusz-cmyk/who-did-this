# Handoff: wydanie w App Store

Dokument dla sesji Claude Code uruchomionej na Macu z Xcode i z rozszerzeniem Claude in Chrome, w którym właściciel jest zalogowany na developer.apple.com i appstoreconnect.apple.com.

## Kontekst

Gra „Who Did This?! Cat Chaos” (HTML5, opakowana Capacitorem 8 na iOS) jest gotowa do wydania.

- Repozytorium: https://github.com/ermariusz-cmyk/who-did-this (gałąź `main`). Sklonuj je lokalnie.
- Wersja w przeglądarce: https://ermariusz-cmyk.github.io/who-did-this/

## Co jest gotowe

| Ścieżka | Zawartość |
|---|---|
| `index.html`, `a/`, `s/`, `f/` | Gra |
| `store/STORE.md` | Teksty do App Store Connect (EN i PL), kategorie, wiek, ankieta prywatności, pola zakupu w aplikacji, notatka dla recenzenta |
| `store/screenshots/en/1-5.jpg`, `store/screenshots/pl/1-5.jpg` | Zrzuty 1320 × 2868 (slot iPhone 6.9") |
| `store/iap-review-en.png` | Zrzut ekranu zakupu do recenzji |
| `icon-1024.png` | Ikona |
| `privacy.html`, `support.html` | Strony prywatności i wsparcia (adresy w `STORE.md` już działają) |
| `ios-app/` | Projekt Capacitor (wtyczki `@capacitor/haptics`, `@capgo/native-purchases`); instrukcja w `ios-app/README.md`; skrypty `npm run ios:add`, `ios:sync`, `ios:open` |
| `.github/workflows/ios-testflight.yml` | Alternatywne budowanie na GitHubie (niepotrzebne przy budowaniu w Xcode) |

## Model zakupu

- Aplikacja darmowa. Salon, Kuchnia i Biuro (30 poziomów) są za darmo.
- Jeden zakup **Non-Consumable** o Product ID dokładnie **`fullhouse`** otwiera Łazienkę, Sypialnię, Strych i Ogród (40 poziomów).
- Cena 2,99 USD, Family Sharing włączone.
- Kod gry obsługuje już zakup, przywracanie zakupów, zgodę rodzica (Ask to Buy) i sprawdzanie zakupu przy starcie.
- Wersja w przeglądarce nie ma blokady.

## Zadania

1. **Bundle ID: `com.loopworks.whodidthis`** (ustalony z właścicielem; przedrostek `com.loopworks` jest wspólny dla wszystkich jego aplikacji). Jest już wpisany w `ios-app/capacitor.config.json`.
2. **developer.apple.com → Identifiers:** zarejestruj App ID z tym Bundle ID. In-App Purchase jest domyślnie włączone.
3. **App Store Connect → Apps → „+”:** nowa aplikacja iOS „Who Did This?! Cat Chaos”, język główny English (U.S.), ten Bundle ID, SKU `whodidthis`.
4. **Wersja 1.0** według `store/STORE.md`:
   - nazwa, podtytuł, tekst promocyjny, opis, słowa kluczowe, Support URL, Privacy Policy URL, copyright;
   - lokalizacja Polish z polskimi tekstami;
   - kategorie Games → Casual + Action;
   - wiek 4+ (wszystkie odpowiedzi „None”);
   - App Privacy: „Data Not Collected”;
   - cena: Free.
5. **Zrzuty:** `store/screenshots/en` do lokalizacji EN, `store/screenshots/pl` do PL (slot 6.9").
6. **Monetization → In-App Purchases → „+”:** Non-Consumable, pola z sekcji „In-app purchase” w `STORE.md`, zrzut `store/iap-review-en.png`, nazwy i opisy EN i PL.
7. **Budowanie lokalne:**

   ```bash
   cd ios-app
   ```

   ```bash
   npm install
   ```

   ```bash
   npm run ios:add
   ```

   ```bash
   npm run ios:sync
   ```

   ```bash
   npm run ios:open
   ```

   W Xcode: target **App** → Signing & Capabilities → Team właściciela, jego Bundle ID, „+ Capability” → **In-App Purchase**. Potem Product → Archive → Distribute App → App Store Connect. Napraw ewentualne błędy kompilacji i zapisz poprawki w repozytorium.
8. **Gdy build pojawi się w TestFlight:** dołącz go do wersji 1.0 i zaznacz zakup `fullhouse` w sekcji „In-App Purchases and Subscriptions” tej wersji.
9. **Nie klikaj „Add for Review” ani „Submit”.** Zatrzymaj się i pokaż właścicielowi, co jest gotowe.

## Zasady

- Nie akceptuj żadnych umów i nie wypełniaj danych bankowych ani podatkowych. Właściciel robi to sam (Business → Agreements → „Paid Apps”). Jeśli to blokuje któryś krok, powiedz o tym i rób dalej resztę.
- E-mail i dane osobowe właściciela nie trafiają do repozytorium ani do commitów.
- Commituj na `main` w `ermariusz-cmyk/who-did-this` z krótkim opisem zmian.
- Raportuj po polsku.

## Czego nie sprawdzono

- Aplikacja nie była jeszcze budowana w Xcode ani uruchamiana na iPhonie.
- Zakup testowano tylko w przeglądarce z udawanym sklepem Apple, nie w sandboxie.
- Testy na telefonie: dźwięk, muzyka, wibracje, pauza po wyjściu z aplikacji, kupno kontem sandbox przez TestFlight.

## Stan na 29.11.2026 (wieczór)

Zrobione: App ID, aplikacja w App Store Connect, build 4 (TestFlight działa na iPhonie, budowany przez GitHub Actions: `.github/workflows/ios-testflight.yml`), strona wersji 1.0 EN i PL (zrzuty 6,3" ze `store/screenshots-6.3/`), App Information (kategorie, wiek 4+), App Privacy („Data Not Collected”), cena Free, dostępność bez Chin i Korei, zakup `fullhouse` wypełniony.

Czeka: aktywacja umowy Paid Apps (weryfikacja banku i podatków do 24 h). Potem: na stronie wersji 1.0 sekcja „In-App Purchases and Subscriptions” → dołączyć `fullhouse`. Do zrobienia przez właściciela: trader status (DSA) w Business. Na końcu „Add for Review” robi właściciel.

## 30.11.2026: wysłane do recenzji

Wersja 1.0 (build 4) i zakup `fullhouse` wysłane razem do App Review. Publikacja ręczna: po akceptacji właściciel klika „Release This Version”, najlepiej po zatwierdzeniu DSA. Przy odrzuceniu: poprawić według maila od Apple, nowy build przez GitHub Actions (Run workflow) i ponowne zgłoszenie.

## 16.12.2026: ponowne wysłanie

Odrzucenie 2.1 (Information Needed): Apple chciało nagrania z iPhone'a od uruchomienia aplikacji i opisu w Notes. Poprawka w buildzie 5: płatne pokoje otwierają się od razu po zakupie (wcześniej były „Locked” do czasu postępów). Wysłane dwa filmy w odpowiedziach App Review, notatki zaktualizowane, wersja 1.0 z buildem 5 wysłana ponownie.
