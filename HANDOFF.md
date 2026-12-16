# Handoff: Who Did This?! Cat Chaos w App Store

Stan na 16.12.2026. Raportuj po polsku.

## Gdzie jesteśmy

**Wersja 1.0 (build 5) i zakup `fullhouse` czekają na recenzję Apple** (status „Waiting for Review”, wysłane 16.12.2026). Właściciel czeka na maila od Apple.

## Następny krok

- **Akceptacja:** właściciel sprawdza w App Store Connect → Business, czy DSA (trader status, 27 krajów UE) jest zatwierdzony, potem na stronie wersji 1.0 klika **Release This Version** (publikacja jest ustawiona na ręczną).
- **Pytanie lub odrzucenie:** poproś o pełną treść wiadomości z App Store Connect → App Review → Messages, popraw, zbuduj nowy build (niżej) i wyślij ponownie. Po zmianach na stronie wersji odrzuconej trzeba kliknąć „Update Review”, inaczej „Resubmit to App Review” jest szary.

## Najważniejsze dane

| Co | Wartość |
|---|---|
| Repozytorium | https://github.com/ermariusz-cmyk/who-did-this (`main`) |
| Bundle ID | `com.loopworks.whodidthis` (przedrostek `com.loopworks` dla wszystkich aplikacji właściciela) |
| App Apple ID | 6840689574 |
| Zakup | Non-Consumable `fullhouse` „The Whole House / Cały dom”, 2,99 USD, Family Sharing, otwiera Łazienkę, Sypialnię, Strych i Ogród |
| Dostępność | 173 kraje, bez Chin kontynentalnych i Korei Południowej (wymagają dodatkowych licencji) |
| Wiek, prywatność | 4+, „Data Not Collected” |
| Teksty do sklepu | `store/STORE.md` (polskie słowa kluczowe: limit 100 **bajtów**, polskie litery liczą się podwójnie) |
| Zrzuty | `store/screenshots-6.3/` (1206 × 2622, slot „iPhone with Dynamic Island, medium display”) |

## Budowanie (bez Maca)

GitHub Actions: `.github/workflows/ios-testflight.yml` buduje na macOS 26 z najnowszym Xcode i wysyła do TestFlight. Numer buildu = numer przebiegu. Uruchomienie:

```bash
gh api -X POST repos/ermariusz-cmyk/who-did-this/actions/workflows/ios-testflight.yml/dispatches -f ref=main -f 'inputs[version]=1.0'
```

Sekrety w repozytorium (ustawione): `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`; zmienna `BUNDLE_ID`. Archiwum budowane bez podpisu, podpis do App Store przy eksporcie (konto nie ma zarejestrowanych urządzeń). Nowa wersja do sklepu wymaga podniesienia `inputs[version]` (np. 1.1).

Po wysłaniu nowego buildu: na stronie wersji w sekcji Build podmień build na nowy.

## Historia recenzji

1. 30.11.2026, build 4: odrzucenie 2.1 „Information Needed”. Apple chciało nagrania z iPhone'a zaczynającego się od uruchomienia aplikacji i opisu (cel, dostęp, usługi zewnętrzne, regiony).
2. 16.12.2026, build 5: poprawka, po której płatne pokoje otwierają się od razu po zakupie (wcześniej były „Locked” do czasu postępów w darmowych pokojach). Dwa filmy wysłane w odpowiedziach App Review, notatka w App Review Information → Notes zaktualizowana. Wysłane ponownie.

## Zasady

- Umów, danych bankowych, podatkowych i DSA nie wypełniasz. Robi to właściciel.
- „Submit” i „Release” klika właściciel.
- E-mail i dane osobowe właściciela nie trafiają do repozytorium.
- Właściciel jest laikiem: prowadź klik po kliku. Interfejs App Store Connect różni się od opisów z pamięci, więc proś o zrzuty ekranu.

## Czego nie sprawdzono

- Zwykłej aktualizacji przez TestFlight z zachowaniem postępu. Postęp zapisuje się w `localStorage` WebView. Właściciel usunął aplikację przed instalacją buildu 5, więc reset był spodziewany.
- Dźwięku, wibracji i pauzy po wyjściu z aplikacji nikt nie zgłaszał jako sprawdzonych.
