SmartExplorer v9 — publikacja na statycznym serwerze HTTPS

1. Prześlij CAŁĄ zawartość tego folderu na serwer HTTPS.
2. Otwórz index.html przez HTTPS. Szyfrowanie wymaga Web Crypto (HTTPS lub localhost).
3. Hasło jest dostarczone ODDZIELNIE, poza paczką WWW. Nie publikuj hasła w katalogu strony.
4. W module Wszystkie narzędzia dostępne są trzy aplikacje HTML. Te same aplikacje dostępne są także z modułów specjalistycznych.
5. Na serwerze nie ma jawnych plików HTML narzędzi: narzędzia są szyfrowane AES-256-GCM, a klucz wyprowadzany z hasła przez PBKDF2-SHA256.
6. Bez hasła skopiowany URL pliku .enc nie uruchomi aplikacji. Jednak każdy może pobrać zaszyfrowany plik i próbować odgadnąć hasło offline. Osoba, która odszyfruje aplikację, może skopiować jej treść. To NIE jest serwerowa autoryzacja.
7. Hasło trzeba podać ponownie po przeładowaniu strony. Klucz nie jest przechowywany w localStorage ani w sessionStorage.
8. PDF pozostają publicznie dostępne po bezpośrednim adresie. Nie umieszczaj w nich danych poufnych.
9. Zewnętrzne skrypty i grafiki niektórych aplikacji wymagają internetu.
10. Aby zmienić hasło, trzeba ponownie zaszyfrować pliki i opublikować nową paczkę.
