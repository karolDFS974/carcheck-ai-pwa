# CarCheck AI — PWA (darmowa wersja na iPhone)

To jest webowa wersja CarCheck AI. Można ją opublikować z Windowsa i dodać do ekranu początkowego iPhone'a. Nie wymaga Apple Developer Program ani App Store.

## Co działa
- responsywny interfejs mobilny w stylu aplikacji;
- analiza podstawowa na podstawie roku i przebiegu (heurystyka, nie wycena);
- zapisywanie ofert lokalnie w przeglądarce (localStorage);
- lista i porównywanie zapisanych ofert;
- podstawowa walidacja formatu VIN;
- kalkulator importu z ręcznie wpisywanymi opłatami;
- lista kontrolna inspekcji;
- tryb offline po pierwszym poprawnym załadowaniu i zarejestrowaniu Service Workera.

## Czego ta wersja NIE robi
- nie pobiera automatycznie ogłoszeń z OTOMOTO, OLX, Allegro ani Gratka;
- nie ma zewnętrznej bazy dekodowania VIN, wyposażenia ani historii szkód;
- nie wykonuje AI analizy zdjęć;
- nie wylicza automatycznie akcyzy, VAT ani cła;
- dane ofert są lokalne dla danej przeglądarki/urządzenia i nie synchronizują się między urządzeniami.

## Publikacja bezpłatnie przez GitHub Pages (Windows)

1. Zaloguj się do GitHub i utwórz prywatne lub publiczne repozytorium `carcheck-ai-pwa`.
2. Rozpakuj ZIP na komputerze.
3. Wejdź do repozytorium → **Add file** → **Upload files**.
4. Przeciągnij zawartość folderu `CarCheckAI_PWA` (nie sam folder nadrzędny) tak, aby `index.html` i `manifest.webmanifest` znajdowały się w głównym katalogu repozytorium.
5. Zatwierdź przez **Commit changes**.
6. Otwórz **Settings → Pages**.
7. W sekcji **Build and deployment** wybierz **Deploy from a branch**, branch `main`, folder `/ (root)`, następnie **Save**.
8. Po opublikowaniu GitHub pokaże adres w rodzaju `https://TWOJ_LOGIN.github.io/carcheck-ai-pwa/`. Otwórz go w Safari na iPhonie.

## Instalacja na iPhonie
1. Otwórz adres GitHub Pages w Safari (nie w przeglądarce wewnątrz aplikacji).
2. Naciśnij **Udostępnij**.
3. Wybierz **Dodaj do ekranu początkowego**.
4. Włącz opcję **Otwórz jako aplikację internetową**, jeśli jest widoczna.
5. Naciśnij **Dodaj**.

## Aktualizacja
Po zmianach w plikach zrób Commit changes. Przy zmianach wersji pamięci podręcznej zwiększ wartość `carcheck-ai-pwa-v1` w `sw.js`. Na iPhonie zamknij i ponownie uruchom aplikację; jeśli stara wersja się utrzymuje, usuń ikonę i dodaj ją ponownie.

## Prywatność
Dane zapisanych ofert są trzymane lokalnie w pamięci przeglądarki. Nie wpisuj danych wrażliwych. Usunięcie danych witryny lub przeglądarki może skasować zapisane oferty.
