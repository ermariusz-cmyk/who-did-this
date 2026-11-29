# Aplikacja na iPhone'a: instrukcja

Ten katalog zamienia grę z przeglądarki w aplikację iOS (przez Capacitor). Gra jest w całości spakowana w aplikacji i działa bez internetu.

**Stan:** szkielet generuje się poprawnie i jest skonfigurowany (ikona, ekran startowy, tylko pion, tylko iPhone). Samego budowania w Xcode i wysyłki do Apple nie dało się tu sprawdzić, bo wymagają konta Apple Developer. Pierwsze uruchomienie może więc wymagać drobnej poprawki.

## Co musisz mieć

1. **Konto Apple Developer** (99 USD rocznie): https://developer.apple.com/programs/enroll/
2. **Identyfikator aplikacji** (Bundle ID), na przykład `com.twojanazwa.whodidthis`. Wymyślasz go sam, raz na zawsze.
3. **Wpis aplikacji w App Store Connect**: https://appstoreconnect.apple.com → Aplikacje → „+” → Nowa aplikacja → iOS, nazwa „Who Did This?! Cat Chaos”, język główny angielski, wybrany Bundle ID.

4. **Umowa o płatnych aplikacjach** (konieczna, żeby działał zakup w aplikacji, nawet w TestFlight): App Store Connect → Business → Agreements → „Paid Apps”, potem konto bankowe i formularze podatkowe (dla Polski m.in. formularz W-8BEN).
5. **Zakup w aplikacji** o identyfikatorze **`fullhouse`**: wszystkie pola są w `store/STORE.md`, sekcja „In-app purchase”.

Teksty do sklepu, zrzuty ekranu i ikona leżą w katalogu `store/`.

## Jak działa zakup

- Darmowe: Salon, Kuchnia, Biuro (30 poziomów). Zakup `fullhouse` (jednorazowy, „Non-Consumable”) otwiera Łazienkę, Sypialnię, Strych i Ogród.
- Okno zakupu pojawia się, gdy gracz chce wejść do płatnego pokoju albo stuknie kartę „Cały dom” w menu.
- „Przywróć zakupy” jest w oknie zakupu i w menu (Apple tego wymaga).
- Przy starcie gra pyta Apple o zakupy tego Apple ID, więc po reinstalacji albo na nowym telefonie pokoje otwierają się same. Działa też zgoda rodzica (Ask to Buy) zatwierdzona później.
- Wersja w przeglądarce (GitHub Pages, itch.io) nie ma blokady i nadal jest cała za darmo.

## Testowanie zakupu

1. App Store Connect → Użytkownicy i dostęp → Sandbox → dodaj testera (nowy e-mail, którego nie używasz jako Apple ID).
2. Na iPhonie: Ustawienia → App Store → na dole „Konto sandbox” → zaloguj się testerem.
3. Zainstaluj wersję z TestFlight i kup „Cały dom”. Sandbox nie pobiera pieniędzy.

## Droga A: bez Maca (GitHub buduje za Ciebie)

W repozytorium jest gotowy przepis `.github/workflows/ios-testflight.yml`. Uruchamia się tylko ręcznie.

1. W App Store Connect → Użytkownicy i dostęp → Integracje → **Klucze App Store Connect API** utwórz klucz z rolą **Admin**. Zapisz: Key ID, Issuer ID i pobierz plik `.p8` (da się pobrać tylko raz).
2. Team ID znajdziesz na https://developer.apple.com/account → Membership details.
3. Na GitHubie: repozytorium → Settings → Secrets and variables → Actions:
   - zakładka **Secrets**: `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8` (cała treść pliku .p8), `APPLE_TEAM_ID`
   - zakładka **Variables**: `BUNDLE_ID`
4. Zakładka **Actions** → „iOS TestFlight” → **Run workflow**.
5. Po kilkunastu minutach wersja pojawi się w App Store Connect → TestFlight. Instalujesz ją na telefonie przez aplikację TestFlight.

Kluczy nie wklejaj nigdzie indziej niż w GitHub Secrets.

## Droga B: na Macu z Xcode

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

W Xcode: zaznacz projekt **App** → Signing & Capabilities → wybierz swój Team, wpisz Bundle ID i dodaj „+ Capability” → **In-App Purchase**. Potem Product → Archive → Distribute App → App Store Connect.

Po każdej zmianie w grze wystarczy `npm run ios:sync`.

## Przed wysłaniem do recenzji

- Zagraj na prawdziwym telefonie przez TestFlight: dźwięk, muzyka, wibracje przy tłuczeniu, pauza po wyjściu z aplikacji.
- W App Store Connect wklej teksty ze `store/STORE.md`, dodaj zrzuty ze `store/screenshots/`, ustaw wiek 4+, w ankiecie prywatności wybierz „Dane nie są zbierane”.
- Adres polityki prywatności: https://ermariusz-cmyk.github.io/who-did-this/privacy.html
- Adres wsparcia: https://ermariusz-cmyk.github.io/who-did-this/support.html
